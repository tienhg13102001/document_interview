# Node.js Backend - Kiến Thức Thực Tế Dự Án

---

## 1. Khởi tạo dự án

```bash
npm init -y
npm install express mongoose dotenv bcrypt jsonwebtoken joi helmet cors express-rate-limit
npm install -D nodemon jest supertest
```

**package.json scripts:**
```json
{
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "test": "jest --runInBand"
  }
}
```

**Cấu trúc thư mục chuẩn:**
```
src/
├── config/
│   └── database.js       # kết nối MongoDB
├── controllers/           # xử lý request/response
│   └── userController.js
├── middlewares/           # auth, validate, error...
│   ├── auth.js
│   ├── validate.js
│   └── errorHandler.js
├── models/                # Mongoose schemas
│   └── User.js
├── routes/                # định nghĩa API endpoints
│   └── userRoutes.js
├── services/              # business logic
│   └── userService.js
├── validators/            # Joi schemas
│   └── userValidator.js
└── app.js                 # setup Express
server.js                  # khởi động server
.env
```

---

## 2. Cấu hình Express (app.js)

```js
const express = require('express')
const cors = require('cors')
const helmet = require('helmet')
const rateLimit = require('express-rate-limit')

const userRoutes = require('./routes/userRoutes')
const errorHandler = require('./middlewares/errorHandler')

const app = express()

// Security middleware
app.use(helmet())
app.use(cors({
  origin: process.env.CLIENT_URL,
  credentials: true
}))
app.use(rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100
}))

// Parse body
app.use(express.json())
app.use(express.urlencoded({ extended: true }))

// Routes
app.use('/api/v1/users', userRoutes)
app.use('/api/v1/auth', require('./routes/authRoutes'))

// Health check
app.get('/health', (req, res) => res.json({ status: 'OK' }))

// 404
app.use((req, res) => {
  res.status(404).json({ success: false, message: 'Route not found' })
})

// Global error handler — phải đặt cuối cùng
app.use(errorHandler)

module.exports = app
```

**server.js:**
```js
require('dotenv').config()
const app = require('./src/app')
const connectDB = require('./src/config/database')

const PORT = process.env.PORT || 3000

connectDB().then(() => {
  app.listen(PORT, () => console.log(`Server running on port ${PORT}`))
})
```

---

## 3. Kết nối Database

```js
// src/config/database.js
const mongoose = require('mongoose')

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGODB_URI)
    console.log('MongoDB connected')
  } catch (err) {
    console.error('MongoDB connection error:', err)
    process.exit(1)
  }
}

module.exports = connectDB
```

**.env:**
```
PORT=3000
MONGODB_URI=mongodb://localhost:27017/myapp
JWT_SECRET=your-super-secret-key-change-this
JWT_EXPIRES_IN=15m
CLIENT_URL=http://localhost:5173
```

---

## 4. Model (Mongoose Schema)

```js
// src/models/User.js
const mongoose = require('mongoose')
const bcrypt = require('bcrypt')

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true,
    minlength: 2,
    maxlength: 50
  },
  email: {
    type: String,
    required: [true, 'Email is required'],
    unique: true,
    lowercase: true,
    trim: true
  },
  password: {
    type: String,
    required: true,
    minlength: 8,
    select: false    // mặc định KHÔNG trả password khi query
  },
  role: {
    type: String,
    enum: ['user', 'admin'],
    default: 'user'
  },
  avatar: String,
  isActive: {
    type: Boolean,
    default: true
  }
}, {
  timestamps: true  // tự thêm createdAt và updatedAt
})

// Hash password trước khi save — chỉ khi password thay đổi
userSchema.pre('save', async function (next) {
  if (!this.isModified('password')) return next()
  this.password = await bcrypt.hash(this.password, 12)
  next()
})

// Method kiểm tra password
userSchema.methods.comparePassword = async function (plainPassword) {
  return bcrypt.compare(plainPassword, this.password)
}

// Ẩn password khi convert sang JSON (kể cả khi select: false không hoạt động)
userSchema.methods.toJSON = function () {
  const obj = this.toObject()
  delete obj.password
  return obj
}

module.exports = mongoose.model('User', userSchema)
```

---

## 5. Validation (Joi)

```js
// src/validators/userValidator.js
const Joi = require('joi')

const registerSchema = Joi.object({
  name: Joi.string().min(2).max(50).required().messages({
    'string.min': 'Tên phải có ít nhất 2 ký tự',
    'any.required': 'Tên là bắt buộc'
  }),
  email: Joi.string().email().required().messages({
    'string.email': 'Email không hợp lệ',
    'any.required': 'Email là bắt buộc'
  }),
  password: Joi.string()
    .min(8)
    .pattern(/^(?=.*[A-Z])(?=.*\d)/)
    .required()
    .messages({
      'string.min': 'Mật khẩu tối thiểu 8 ký tự',
      'string.pattern.base': 'Mật khẩu phải có ít nhất 1 chữ hoa và 1 số'
    })
})

const loginSchema = Joi.object({
  email: Joi.string().email().required(),
  password: Joi.string().required()
})

const updateUserSchema = Joi.object({
  name: Joi.string().min(2).max(50),
  avatar: Joi.string().uri()
}).min(1)  // phải có ít nhất 1 field

module.exports = { registerSchema, loginSchema, updateUserSchema }
```

```js
// src/middlewares/validate.js
const validate = (schema) => (req, res, next) => {
  const { error, value } = schema.validate(req.body, {
    abortEarly: false,   // trả tất cả lỗi, không dừng ở lỗi đầu tiên
    stripUnknown: true   // bỏ qua fields không có trong schema
  })

  if (error) {
    const details = error.details.map(d => ({
      field: d.path.join('.'),
      message: d.message.replace(/['"]/g, '')
    }))
    return res.status(422).json({ success: false, message: 'Validation failed', errors: details })
  }

  req.body = value  // dùng value đã được clean/sanitize
  next()
}

module.exports = validate
```

---

## 6. Authentication (Đăng ký / Đăng nhập / JWT)

```js
// src/controllers/authController.js
const jwt = require('jsonwebtoken')
const User = require('../models/User')

const signToken = (userId) => jwt.sign(
  { userId },
  process.env.JWT_SECRET,
  { expiresIn: process.env.JWT_EXPIRES_IN }
)

// POST /api/v1/auth/register
const register = async (req, res, next) => {
  try {
    const { name, email, password } = req.body

    const existing = await User.findOne({ email })
    if (existing) {
      return res.status(409).json({ success: false, message: 'Email đã được sử dụng' })
    }

    const user = await User.create({ name, email, password })
    const token = signToken(user._id)

    res.status(201).json({ success: true, token, data: { user } })
  } catch (err) {
    next(err)
  }
}

// POST /api/v1/auth/login
const login = async (req, res, next) => {
  try {
    const { email, password } = req.body

    // Phải select('+password') vì schema có select: false
    const user = await User.findOne({ email }).select('+password')

    // Dùng thông báo chung, không tiết lộ email có tồn tại không
    if (!user || !(await user.comparePassword(password))) {
      return res.status(401).json({ success: false, message: 'Email hoặc mật khẩu không đúng' })
    }

    if (!user.isActive) {
      return res.status(403).json({ success: false, message: 'Tài khoản đã bị khóa' })
    }

    const token = signToken(user._id)
    res.json({ success: true, token, data: { user } })
  } catch (err) {
    next(err)
  }
}

// GET /api/v1/auth/me
const getMe = async (req, res) => {
  res.json({ success: true, data: { user: req.user } })
}

module.exports = { register, login, getMe }
```

---

## 7. Auth Middleware (Bảo vệ routes)

```js
// src/middlewares/auth.js
const jwt = require('jsonwebtoken')
const User = require('../models/User')

// Xác thực: kiểm tra token có hợp lệ không
const protect = async (req, res, next) => {
  try {
    const authHeader = req.headers.authorization
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return res.status(401).json({ success: false, message: 'Vui lòng đăng nhập' })
    }

    const token = authHeader.split(' ')[1]
    const decoded = jwt.verify(token, process.env.JWT_SECRET)

    const user = await User.findById(decoded.userId)
    if (!user || !user.isActive) {
      return res.status(401).json({ success: false, message: 'Tài khoản không hợp lệ' })
    }

    req.user = user  // gắn user vào request để dùng ở controller
    next()
  } catch (err) {
    if (err.name === 'JsonWebTokenError') {
      return res.status(401).json({ success: false, message: 'Token không hợp lệ' })
    }
    if (err.name === 'TokenExpiredError') {
      return res.status(401).json({ success: false, message: 'Token đã hết hạn, vui lòng đăng nhập lại' })
    }
    next(err)
  }
}

// Phân quyền: kiểm tra role (dùng SAU protect)
const authorize = (...roles) => (req, res, next) => {
  if (!roles.includes(req.user.role)) {
    return res.status(403).json({ success: false, message: 'Bạn không có quyền thực hiện hành động này' })
  }
  next()
}

module.exports = { protect, authorize }
```

---

## 8. CRUD Controller

```js
// src/controllers/userController.js
const User = require('../models/User')

// GET /api/v1/users — danh sách có phân trang, tìm kiếm
const getUsers = async (req, res, next) => {
  try {
    const { page = 1, limit = 10, search = '', sort = '-createdAt', role } = req.query

    // Build filter
    const filter = {}
    if (search) {
      filter.$or = [
        { name: { $regex: search, $options: 'i' } },
        { email: { $regex: search, $options: 'i' } }
      ]
    }
    if (role) filter.role = role

    const skip = (Number(page) - 1) * Number(limit)

    // Chạy song song 2 query (nhanh hơn chạy tuần tự)
    const [users, total] = await Promise.all([
      User.find(filter).sort(sort).skip(skip).limit(Number(limit)),
      User.countDocuments(filter)
    ])

    res.json({
      success: true,
      data: { users },
      meta: {
        total,
        page: Number(page),
        limit: Number(limit),
        totalPages: Math.ceil(total / Number(limit))
      }
    })
  } catch (err) {
    next(err)
  }
}

// GET /api/v1/users/:id
const getUserById = async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id)
    if (!user) {
      return res.status(404).json({ success: false, message: 'Không tìm thấy user' })
    }
    res.json({ success: true, data: { user } })
  } catch (err) {
    next(err)
  }
}

// PATCH /api/v1/users/:id
const updateUser = async (req, res, next) => {
  try {
    // Chỉ admin hoặc chính user mới được update
    if (req.user.role !== 'admin' && req.user._id.toString() !== req.params.id) {
      return res.status(403).json({ success: false, message: 'Không có quyền' })
    }

    const user = await User.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true, runValidators: true }  // new: trả document mới sau update
    )

    if (!user) {
      return res.status(404).json({ success: false, message: 'Không tìm thấy user' })
    }

    res.json({ success: true, data: { user } })
  } catch (err) {
    next(err)
  }
}

// DELETE /api/v1/users/:id
const deleteUser = async (req, res, next) => {
  try {
    const user = await User.findByIdAndDelete(req.params.id)
    if (!user) {
      return res.status(404).json({ success: false, message: 'Không tìm thấy user' })
    }
    res.status(204).send()
  } catch (err) {
    next(err)
  }
}

module.exports = { getUsers, getUserById, updateUser, deleteUser }
```

---

## 9. Routes

```js
// src/routes/userRoutes.js
const express = require('express')
const router = express.Router()
const { protect, authorize } = require('../middlewares/auth')
const validate = require('../middlewares/validate')
const { updateUserSchema } = require('../validators/userValidator')
const { getUsers, getUserById, updateUser, deleteUser } = require('../controllers/userController')

router.use(protect)  // tất cả routes dưới đây cần đăng nhập

router.get('/', authorize('admin'), getUsers)
router.get('/:id', getUserById)
router.patch('/:id', validate(updateUserSchema), updateUser)
router.delete('/:id', authorize('admin'), deleteUser)

module.exports = router
```

```js
// src/routes/authRoutes.js
const express = require('express')
const router = express.Router()
const { protect } = require('../middlewares/auth')
const validate = require('../middlewares/validate')
const { registerSchema, loginSchema } = require('../validators/userValidator')
const { register, login, getMe } = require('../controllers/authController')

router.post('/register', validate(registerSchema), register)
router.post('/login', validate(loginSchema), login)
router.get('/me', protect, getMe)

module.exports = router
```

---

## 10. Error Handler Middleware

```js
// src/middlewares/errorHandler.js
const errorHandler = (err, req, res, next) => {
  console.error(`[${new Date().toISOString()}] ERROR:`, err.message)

  // MongoDB: ID không đúng format (ví dụ findById với string không hợp lệ)
  if (err.name === 'CastError') {
    return res.status(400).json({ success: false, message: 'ID không hợp lệ' })
  }

  // MongoDB: unique index bị vi phạm (ví dụ email trùng)
  if (err.code === 11000) {
    const field = Object.keys(err.keyValue)[0]
    return res.status(409).json({ success: false, message: `${field} đã tồn tại` })
  }

  // Mongoose: schema validation error
  if (err.name === 'ValidationError') {
    const errors = Object.values(err.errors).map(e => ({
      field: e.path,
      message: e.message
    }))
    return res.status(422).json({ success: false, message: 'Dữ liệu không hợp lệ', errors })
  }

  // Lỗi không xác định — không lộ chi tiết ra client
  res.status(err.statusCode || 500).json({
    success: false,
    message: err.statusCode ? err.message : 'Lỗi server, vui lòng thử lại sau'
  })
}

module.exports = errorHandler
```

---

## 11. Upload File (Multer)

```bash
npm install multer
```

```js
// src/middlewares/upload.js
const multer = require('multer')
const path = require('path')

const storage = multer.diskStorage({
  destination: (req, file, cb) => cb(null, 'uploads/'),
  filename: (req, file, cb) => {
    const uniqueName = `${Date.now()}-${Math.round(Math.random() * 1e9)}${path.extname(file.originalname)}`
    cb(null, uniqueName)
  }
})

const fileFilter = (req, file, cb) => {
  const allowed = ['image/jpeg', 'image/png', 'image/webp']
  if (allowed.includes(file.mimetype)) cb(null, true)
  else cb(new Error('Chỉ chấp nhận file ảnh (jpg, png, webp)'), false)
}

module.exports = multer({
  storage,
  fileFilter,
  limits: { fileSize: 5 * 1024 * 1024 }  // 5MB
})
```

```js
// Dùng trong route
const upload = require('../middlewares/upload')

// Upload 1 file với field name là 'avatar'
router.post('/avatar', protect, upload.single('avatar'), async (req, res, next) => {
  try {
    if (!req.file) {
      return res.status(400).json({ success: false, message: 'Vui lòng chọn file' })
    }
    const avatarUrl = `/uploads/${req.file.filename}`
    await User.findByIdAndUpdate(req.user._id, { avatar: avatarUrl })
    res.json({ success: true, data: { avatarUrl } })
  } catch (err) {
    next(err)
  }
})

// Upload nhiều file, tối đa 10
router.post('/gallery', protect, upload.array('images', 10), async (req, res) => {
  const urls = req.files.map(f => `/uploads/${f.filename}`)
  res.json({ success: true, data: { urls } })
})

// Cho phép truy cập file đã upload qua URL
app.use('/uploads', express.static('uploads'))
```

---

## 12. Gọi API bên ngoài (Axios)

```bash
npm install axios
```

```js
const axios = require('axios')

// Tạo axios instance với config chung (tái sử dụng nhiều chỗ)
const apiClient = axios.create({
  baseURL: process.env.PAYMENT_API_URL,
  timeout: 10000,
  headers: { 'X-API-Key': process.env.PAYMENT_API_KEY }
})

// Gọi payment API
const createPayment = async (orderData) => {
  try {
    const response = await apiClient.post('/payments', {
      amount: orderData.total,
      currency: 'VND',
      orderId: orderData._id
    })
    return response.data
  } catch (err) {
    if (err.response) {
      // Server bên ngoài trả lỗi (4xx, 5xx)
      throw new Error(`Payment API error: ${err.response.data.message}`)
    }
    // Network error hoặc timeout
    throw new Error('Không thể kết nối đến cổng thanh toán')
  }
}

// Dùng trong controller
const checkout = async (req, res, next) => {
  try {
    const order = await Order.create({ ...req.body, user: req.user._id })
    const payment = await createPayment(order)
    res.status(201).json({ success: true, data: { order, payment } })
  } catch (err) {
    next(err)
  }
}
```

---

## 13. Gửi Email (Nodemailer)

```bash
npm install nodemailer
```

```js
// src/services/emailService.js
const nodemailer = require('nodemailer')

const transporter = nodemailer.createTransport({
  host: process.env.EMAIL_HOST,    // smtp.gmail.com
  port: 587,
  secure: false,
  auth: {
    user: process.env.EMAIL_USER,
    pass: process.env.EMAIL_PASS   // Gmail: dùng App Password, không dùng password thường
  }
})

const sendEmail = async ({ to, subject, html }) => {
  await transporter.sendMail({
    from: `"MyApp" <${process.env.EMAIL_USER}>`,
    to,
    subject,
    html
  })
}

const sendWelcomeEmail = (user) => sendEmail({
  to: user.email,
  subject: 'Chào mừng bạn đến với MyApp!',
  html: `<h2>Xin chào ${user.name}!</h2><p>Tài khoản đã tạo thành công.</p>`
})

const sendPasswordResetEmail = (user, resetToken) => sendEmail({
  to: user.email,
  subject: 'Đặt lại mật khẩu',
  html: `
    <p>Click vào link để đặt lại mật khẩu (hết hạn sau 10 phút):</p>
    <a href="${process.env.CLIENT_URL}/reset-password?token=${resetToken}">
      Đặt lại mật khẩu
    </a>
  `
})

module.exports = { sendWelcomeEmail, sendPasswordResetEmail }
```

---

## 14. Quên mật khẩu / Đặt lại mật khẩu

```js
const crypto = require('crypto')

// POST /api/v1/auth/forgot-password
const forgotPassword = async (req, res, next) => {
  try {
    const user = await User.findOne({ email: req.body.email })

    // Luôn trả 200 dù email có tồn tại hay không (tránh lộ thông tin)
    if (!user) {
      return res.json({ success: true, message: 'Nếu email tồn tại, bạn sẽ nhận được hướng dẫn' })
    }

    // Tạo token random, lưu hash vào DB (không lưu token gốc)
    const resetToken = crypto.randomBytes(32).toString('hex')
    const hashedToken = crypto.createHash('sha256').update(resetToken).digest('hex')

    user.passwordResetToken = hashedToken
    user.passwordResetExpires = Date.now() + 10 * 60 * 1000  // 10 phút
    await user.save({ validateBeforeSave: false })

    await sendPasswordResetEmail(user, resetToken)  // gửi token gốc qua email

    res.json({ success: true, message: 'Email đã được gửi' })
  } catch (err) {
    next(err)
  }
}

// PATCH /api/v1/auth/reset-password/:token
const resetPassword = async (req, res, next) => {
  try {
    // Hash token từ URL để so sánh với DB
    const hashedToken = crypto.createHash('sha256').update(req.params.token).digest('hex')

    const user = await User.findOne({
      passwordResetToken: hashedToken,
      passwordResetExpires: { $gt: Date.now() }  // chưa hết hạn
    })

    if (!user) {
      return res.status(400).json({ success: false, message: 'Token không hợp lệ hoặc đã hết hạn' })
    }

    user.password = req.body.password
    user.passwordResetToken = undefined   // xóa token sau khi dùng
    user.passwordResetExpires = undefined
    await user.save()

    res.json({ success: true, message: 'Đặt lại mật khẩu thành công' })
  } catch (err) {
    next(err)
  }
}
```

---

## 15. Populate (JOIN trong Mongoose)

```js
// Model Product có tham chiếu đến Category và User
const productSchema = new mongoose.Schema({
  name: String,
  price: Number,
  category: { type: mongoose.Schema.Types.ObjectId, ref: 'Category' },
  createdBy: { type: mongoose.Schema.Types.ObjectId, ref: 'User' }
})

// Lấy product kèm thông tin liên quan
const product = await Product.findById(id)
  .populate('category', 'name slug')    // chỉ lấy name, slug của Category
  .populate('createdBy', 'name email')  // chỉ lấy name, email của User

// Populate trong array lồng nhau
const order = await Order.findById(id)
  .populate({
    path: 'items.product',
    select: 'name price image'
  })
  .populate('user', 'name email phone')

// Kết quả trả về:
// order.user = { name: 'Alice', email: 'alice@...' }  thay vì chỉ là ObjectId
```

---

## 16. Pagination + Search + Filter (Pattern chuẩn)

```js
// Dùng trong bất kỳ GET list endpoint nào
// URL: GET /api/v1/products?page=2&limit=10&search=iphone&category=electronics&sort=-price

const getProducts = async (req, res, next) => {
  try {
    const {
      page = 1,
      limit = 10,
      search,
      sort = '-createdAt',
      category,
      minPrice,
      maxPrice
    } = req.query

    // Build filter động
    const filter = {}
    if (search) {
      filter.$or = [
        { name: { $regex: search, $options: 'i' } },
        { description: { $regex: search, $options: 'i' } }
      ]
    }
    if (category) filter.category = category
    if (minPrice || maxPrice) {
      filter.price = {}
      if (minPrice) filter.price.$gte = Number(minPrice)
      if (maxPrice) filter.price.$lte = Number(maxPrice)
    }

    const pageNum = Number(page)
    const limitNum = Math.min(Number(limit), 100)  // tối đa 100/trang
    const skip = (pageNum - 1) * limitNum

    const [products, total] = await Promise.all([
      Product.find(filter)
        .sort(sort)
        .skip(skip)
        .limit(limitNum)
        .populate('category', 'name'),
      Product.countDocuments(filter)
    ])

    res.json({
      success: true,
      data: { products },
      meta: {
        total,
        page: pageNum,
        limit: limitNum,
        totalPages: Math.ceil(total / limitNum),
        hasNext: pageNum < Math.ceil(total / limitNum),
        hasPrev: pageNum > 1
      }
    })
  } catch (err) {
    next(err)
  }
}
```

---

## 17. Transaction (Nhiều thao tác DB phải thành công cùng lúc)

```js
// Ví dụ: tạo đơn hàng + trừ tồn kho — phải thành công cả 2 hoặc rollback hết
const createOrder = async (req, res, next) => {
  const session = await mongoose.startSession()
  session.startTransaction()

  try {
    const { items, shippingAddress } = req.body

    // Kiểm tra và trừ tồn kho từng sản phẩm
    for (const item of items) {
      const product = await Product.findById(item.productId).session(session)
      if (!product) throw new Error(`Sản phẩm ${item.productId} không tồn tại`)
      if (product.stock < item.quantity) throw new Error(`Sản phẩm ${product.name} không đủ hàng`)

      await Product.findByIdAndUpdate(
        item.productId,
        { $inc: { stock: -item.quantity } },
        { session }
      )
    }

    // Tạo đơn hàng
    const [order] = await Order.create([{
      user: req.user._id,
      items,
      shippingAddress,
      total: items.reduce((sum, i) => sum + i.price * i.quantity, 0)
    }], { session })

    await session.commitTransaction()
    res.status(201).json({ success: true, data: { order } })

  } catch (err) {
    await session.abortTransaction()  // rollback tất cả nếu có lỗi
    next(err)
  } finally {
    session.endSession()
  }
}
```

---

## 18. WebSocket với Socket.io (Real-time)

```bash
npm install socket.io
```

```js
// server.js
const http = require('http')
const { Server } = require('socket.io')
const app = require('./src/app')

const server = http.createServer(app)
const io = new Server(server, {
  cors: { origin: process.env.CLIENT_URL, credentials: true }
})

// Auth middleware cho socket
io.use((socket, next) => {
  const token = socket.handshake.auth.token
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET)
    socket.userId = decoded.userId
    next()
  } catch {
    next(new Error('Authentication failed'))
  }
})

io.on('connection', (socket) => {
  console.log(`User ${socket.userId} connected`)

  socket.on('join-room', (roomId) => {
    socket.join(roomId)
  })

  socket.on('send-message', async ({ roomId, content }) => {
    const message = await Message.create({
      room: roomId,
      sender: socket.userId,
      content
    })
    // Broadcast đến tất cả người trong phòng
    io.to(roomId).emit('new-message', message)
  })

  socket.on('disconnect', () => {
    console.log(`User ${socket.userId} disconnected`)
  })
})

server.listen(3000)

// Dùng io từ nơi khác (ví dụ: notify khi có order mới)
module.exports = { io }
```

---

## 19. Testing (Jest + Supertest)

```js
// __tests__/auth.test.js
const request = require('supertest')
const mongoose = require('mongoose')
const app = require('../src/app')
const User = require('../src/models/User')

beforeAll(async () => {
  await mongoose.connect(process.env.MONGODB_TEST_URI)
})

afterAll(async () => {
  await mongoose.connection.dropDatabase()
  await mongoose.disconnect()
})

afterEach(async () => {
  await User.deleteMany()  // dọn data sau mỗi test
})

describe('POST /api/v1/auth/register', () => {
  const validUser = { name: 'Alice', email: 'alice@test.com', password: 'Password1' }

  it('đăng ký thành công → 201 + token', async () => {
    const res = await request(app).post('/api/v1/auth/register').send(validUser)

    expect(res.status).toBe(201)
    expect(res.body.token).toBeDefined()
    expect(res.body.data.user.password).toBeUndefined()  // không được trả password
  })

  it('email đã tồn tại → 409', async () => {
    await request(app).post('/api/v1/auth/register').send(validUser)
    const res = await request(app).post('/api/v1/auth/register').send(validUser)
    expect(res.status).toBe(409)
  })

  it('thiếu email → 422 với thông tin lỗi', async () => {
    const res = await request(app)
      .post('/api/v1/auth/register')
      .send({ name: 'Alice', password: 'Password1' })
    expect(res.status).toBe(422)
    expect(res.body.errors[0].field).toBe('email')
  })
})

describe('Protected routes', () => {
  let token

  beforeEach(async () => {
    await User.create({ name: 'Admin', email: 'admin@test.com', password: 'Password1', role: 'admin' })
    const res = await request(app)
      .post('/api/v1/auth/login')
      .send({ email: 'admin@test.com', password: 'Password1' })
    token = res.body.token
  })

  it('GET /users không có token → 401', async () => {
    const res = await request(app).get('/api/v1/users')
    expect(res.status).toBe(401)
  })

  it('GET /users có token admin → 200', async () => {
    const res = await request(app)
      .get('/api/v1/users')
      .set('Authorization', `Bearer ${token}`)
    expect(res.status).toBe(200)
    expect(res.body.data.users).toBeDefined()
  })
})
```

---

## 20. Câu hỏi phỏng vấn thực tế

### Q: Luồng xử lý một request trong Express như thế nào?
> Request đến → đi qua các **middleware** theo thứ tự (`cors`, `helmet`, `json parser`, `auth middleware`) → vào **route handler/controller** → gọi **model/service** tương tác DB → trả response. Nếu có lỗi, gọi `next(err)` → đến **error handler middleware** ở cuối.

### Q: Middleware là gì? Tại sao thứ tự đăng ký quan trọng?
> Middleware là function `(req, res, next)` chạy giữa request và response. Mỗi middleware phải gọi `next()` để chuyển tiếp, hoặc `res.json()` để kết thúc. Thứ tự quan trọng vì Express chạy tuần tự — ví dụ phải parse JSON trước khi đọc `req.body`, phải xác thực token trước khi kiểm tra quyền.

### Q: JWT hoạt động thế nào? Khác Session chỗ nào?
> **JWT**: server ký token với secret, client lưu và gửi lại mỗi request. Server chỉ cần verify chữ ký, không cần lưu gì (stateless). Phù hợp microservices, mobile.
> **Session**: server lưu session data, client chỉ giữ session ID. Stateful, cần shared storage (Redis) khi có nhiều server. Dễ revoke hơn JWT.

### Q: `select: false` trên password field để làm gì?
> Ẩn password khỏi tất cả query mặc định. Khi cần (login), phải gọi `.select('+password')` rõ ràng. Tránh vô tình trả password ra API response.

### Q: Tại sao dùng `{ new: true }` trong findByIdAndUpdate?
> Mặc định trả document **trước khi update**. `{ new: true }` trả document **sau khi update** — thường cần thiết để trả data mới nhất về client. `{ runValidators: true }` bật schema validation khi update (mặc định tắt).

### Q: Populate là gì? Khi nào nên dùng embedding thay vì populate?
> Populate là JOIN: query thêm collection khác để lấy data liên quan. Tốn thêm query.
> Dùng **embedding** khi data luôn đọc cùng nhau và ít thay đổi (địa chỉ giao hàng trong order). Dùng **populate/reference** khi data dùng ở nhiều nơi hoặc thay đổi độc lập (category của product).

### Q: Transaction dùng khi nào?
> Khi cần **nhiều thao tác DB phải thành công cùng lúc** (atomicity). Ví dụ: tạo order + trừ inventory, chuyển tiền. Nếu 1 bước fail → rollback toàn bộ, tránh dữ liệu không nhất quán.

### Q: Làm sao validate input? Có mấy lớp validate?
> **Lớp 1 — Middleware (Joi)**: kiểm tra format, required, min/max trước khi vào controller. **Lớp 2 — Mongoose schema**: last line of defense khi save/update DB. Nên có cả 2: Joi cho UX tốt (thông báo lỗi rõ ràng), Mongoose cho data integrity.

### Q: Làm sao upload file an toàn?
> Dùng Multer với: (1) `fileFilter` kiểm tra `mimetype` (không dựa vào extension vì dễ fake), (2) `limits.fileSize` giới hạn kích thước, (3) đổi tên file ngẫu nhiên (tránh overwrite và path traversal), (4) lưu ngoài thư mục public hoặc dùng cloud storage (S3).

### Q: Rate limiting là gì? Tại sao cần?
> Giới hạn số request từ 1 IP trong khoảng thời gian nhất định. Chống **brute force** (thử mật khẩu), **DDoS**, spam. Nên áp dụng chặt hơn cho auth endpoints (login: 5 lần/15 phút) so với API thông thường.

### Q: Tại sao không được trả lỗi chi tiết server ra client?
> Lỗi 500 có thể lộ stack trace, tên thư viện, cấu trúc DB, giúp attacker tìm điểm yếu. Với lỗi server, chỉ trả thông báo chung. Log đầy đủ phía server (file hoặc monitoring service) để team debug nội bộ.

---

## 21. Node.js Lý Thuyết - Kiến Thức Phỏng Vấn

---

### 21.1 Event Loop (đủ để trả lời phỏng vấn)

Node.js chạy **single-threaded** nhưng xử lý được nhiều request nhờ **non-blocking I/O**. Thay vì chờ (đọc file, gọi DB), Node.js đăng ký callback rồi tiếp tục chạy việc khác.

**Thứ tự ưu tiên trong 1 vòng lặp:**
```
1. Synchronous code          ← chạy trước tiên
2. process.nextTick()        ← microtask, chạy ngay sau sync
3. Promise.then() / async    ← microtask
4. setTimeout / setInterval  ← macrotask (timer)
5. I/O callbacks             ← đọc file, network xong
6. setImmediate              ← sau I/O
```

```js
console.log('1 - sync')

setTimeout(() => console.log('4 - setTimeout'), 0)

Promise.resolve().then(() => console.log('3 - Promise'))

process.nextTick(() => console.log('2 - nextTick'))

console.log('1b - sync')

// Output: 1 → 1b → 2 → 3 → 4
```

**Điểm mấu chốt:** Code đồng bộ nặng (vòng lặp lớn, tính toán phức tạp) sẽ **block event loop**, làm toàn bộ ứng dụng bị treo. Đây là lý do không nên làm việc CPU-intensive trong Node.js thông thường.

---

### 21.2 Callback → Promise → Async/Await

**Callback (cũ):**
```js
fs.readFile('data.txt', 'utf8', (err, data) => {
  if (err) return console.error(err)
  console.log(data)
})
// Vấn đề: Callback hell khi lồng nhiều tầng
```

**Promise:**
```js
const readFile = (path) => new Promise((resolve, reject) => {
  fs.readFile(path, 'utf8', (err, data) => {
    if (err) reject(err)
    else resolve(data)
  })
})

readFile('data.txt')
  .then(data => console.log(data))
  .catch(err => console.error(err))
```

**Async/Await (hiện tại):**
```js
const readFile = require('fs').promises.readFile  // Node.js tích hợp sẵn

const main = async () => {
  try {
    const data = await readFile('data.txt', 'utf8')
    console.log(data)
  } catch (err) {
    console.error(err)
  }
}

// Chạy nhiều tác vụ song song (không await từng cái)
const [users, products] = await Promise.all([
  User.find(),
  Product.find()
])

// Promise.allSettled — không fail nếu 1 trong số reject
const results = await Promise.allSettled([
  fetchUser(1),
  fetchUser(2),
  fetchUser(999)  // có thể fail
])
results.forEach(r => {
  if (r.status === 'fulfilled') console.log(r.value)
  else console.error(r.reason)
})
```

---

### 21.3 CommonJS vs ES Modules

```js
// CommonJS (mặc định Node.js — file .js)
const express = require('express')
const { readFile } = require('fs')
module.exports = { myFunction }
module.exports = MyClass

// ES Modules (thêm "type": "module" trong package.json, hoặc dùng .mjs)
import express from 'express'
import { readFile } from 'fs/promises'
export { myFunction }
export default MyClass
```

**Khác biệt quan trọng:**
- `require` chạy **synchronous**, `import` chạy **asynchronous**
- `require` có thể gọi ở bất kỳ đâu trong code, `import` phải ở top-level
- CommonJS: không có `__dirname`/`__filename` trong ESM (phải dùng `import.meta.url`)
- Hầu hết dự án Node.js hiện tại vẫn dùng **CommonJS**

---

### 21.4 Xử lý lỗi Async đúng cách

```js
// ❌ Sai — lỗi async không được catch
app.get('/bad', (req, res) => {
  User.findById(req.params.id).then(user => res.json(user))
  // Nếu findById reject → UnhandledPromiseRejection → crash server
})

// ✅ Đúng — luôn catch lỗi
app.get('/good', async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id)
    res.json(user)
  } catch (err) {
    next(err)  // chuyển đến error handler
  }
})

// ✅ Wrapper tái sử dụng — tránh viết try/catch ở mọi controller
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next)

app.get('/users', asyncHandler(async (req, res) => {
  const users = await User.find()
  res.json(users)
}))

// Bắt lỗi toàn cục (phương án cuối)
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection:', reason)
  // Trong production: log lỗi rồi graceful shutdown
  process.exit(1)
})

process.on('uncaughtException', (err) => {
  console.error('Uncaught Exception:', err)
  process.exit(1)
})
```

---

### 21.5 Core Modules Quan Trọng

**`fs` — Đọc/ghi file:**
```js
const fs = require('fs').promises  // dùng bản Promise

// Đọc file
const data = await fs.readFile('./config.json', 'utf8')
const config = JSON.parse(data)

// Ghi file
await fs.writeFile('./output.txt', 'Hello World', 'utf8')

// Kiểm tra file tồn tại
try {
  await fs.access('./file.txt')
  console.log('File exists')
} catch {
  console.log('File not found')
}

// Đọc danh sách file trong thư mục
const files = await fs.readdir('./uploads')
```

**`path` — Xử lý đường dẫn:**
```js
const path = require('path')

path.join(__dirname, 'uploads', 'avatar.jpg')  // ghép đường dẫn an toàn
path.extname('photo.jpg')                       // → '.jpg'
path.basename('/uploads/photo.jpg')             // → 'photo.jpg'
path.dirname('/uploads/photo.jpg')              // → '/uploads'
path.resolve('./src')                           // → absolute path
```

**`crypto` — Mã hóa:**
```js
const crypto = require('crypto')

// Tạo token random (dùng cho reset password, API key)
const token = crypto.randomBytes(32).toString('hex')

// Hash (SHA-256)
const hash = crypto.createHash('sha256').update(token).digest('hex')

// HMAC (verify webhook từ bên thứ 3)
const signature = crypto
  .createHmac('sha256', process.env.WEBHOOK_SECRET)
  .update(JSON.stringify(payload))
  .digest('hex')
```

**`events` — EventEmitter:**
```js
const EventEmitter = require('events')

class OrderService extends EventEmitter {
  async createOrder(data) {
    const order = await Order.create(data)
    this.emit('order:created', order)  // phát sự kiện
    return order
  }
}

const orderService = new OrderService()
orderService.on('order:created', async (order) => {
  await sendOrderConfirmationEmail(order)  // xử lý sau
  await updateInventory(order)
})
```

**`os` — Thông tin hệ thống:**
```js
const os = require('os')
os.cpus().length   // số CPU cores (dùng để tính cluster workers)
os.totalmem()      // tổng RAM
os.freemem()       // RAM còn trống
os.hostname()      // tên máy
```

---

### 21.6 Streams (Xử lý dữ liệu lớn)

Stream giúp xử lý file lớn mà **không load hết vào RAM**.

```js
const fs = require('fs')

// ❌ Tệ — load toàn bộ file vào memory
app.get('/download', (req, res) => {
  const data = fs.readFileSync('./large-file.csv')  // có thể hết RAM
  res.send(data)
})

// ✅ Tốt — stream trực tiếp đến response
app.get('/download', (req, res) => {
  res.setHeader('Content-Type', 'text/csv')
  const stream = fs.createReadStream('./large-file.csv')
  stream.pipe(res)  // pipe stream vào HTTP response
  stream.on('error', (err) => next(err))
})

// Transform stream — đọc CSV lớn, xử lý từng dòng
const readline = require('readline')

const processLargeCSV = async (filePath) => {
  const fileStream = fs.createReadStream(filePath)
  const rl = readline.createInterface({ input: fileStream })

  for await (const line of rl) {
    // Xử lý từng dòng — không bao giờ hết memory dù file 10GB
    await processLine(line)
  }
}
```

---

### 21.7 Clustering + PM2 (Scale Node.js)

Node.js chỉ dùng 1 CPU core mặc định. Cluster cho phép tận dụng tất cả cores.

```js
// cluster.js
const cluster = require('cluster')
const os = require('os')

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length
  console.log(`Master PID: ${process.pid}, forking ${numCPUs} workers`)

  // Tạo 1 worker cho mỗi CPU core
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork()
  }

  cluster.on('exit', (worker, code) => {
    console.log(`Worker ${worker.process.pid} died, restarting...`)
    cluster.fork()  // tự restart khi worker crash
  })
} else {
  // Mỗi worker chạy server độc lập
  require('./src/server')
  console.log(`Worker PID: ${process.pid} started`)
}
```

**PM2 (Production — dùng thay cluster thủ công):**
```bash
npm install -g pm2

pm2 start src/server.js -i max    # chạy trên tất cả CPU cores
pm2 start src/server.js -i 4      # chạy 4 instances
pm2 list                           # xem danh sách processes
pm2 logs                           # xem logs
pm2 monit                          # monitor realtime
pm2 restart all                    # restart tất cả
pm2 save && pm2 startup            # tự start khi reboot
```

**ecosystem.config.js (PM2 config file):**
```js
module.exports = {
  apps: [{
    name: 'myapp',
    script: 'src/server.js',
    instances: 'max',
    exec_mode: 'cluster',
    env_production: {
      NODE_ENV: 'production',
      PORT: 3000
    },
    max_memory_restart: '500M',  // restart nếu dùng quá 500MB RAM
    error_file: 'logs/error.log',
    out_file: 'logs/out.log'
  }]
}
// Chạy: pm2 start ecosystem.config.js --env production
```

---

### 21.8 Environment Variables & Cấu hình

```js
// .env
NODE_ENV=development
PORT=3000
MONGODB_URI=mongodb://localhost:27017/myapp
JWT_SECRET=super-secret-at-least-32-chars-long
JWT_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=7d

// Không commit .env lên git — thêm vào .gitignore
// .gitignore
.env
.env.local
.env.production
```

```js
// src/config/env.js — validate env vars khi khởi động
const required = ['MONGODB_URI', 'JWT_SECRET', 'EMAIL_USER', 'EMAIL_PASS']

required.forEach(key => {
  if (!process.env[key]) {
    console.error(`❌ Missing required env var: ${key}`)
    process.exit(1)
  }
})

// Xuất config đã validate — tránh dùng process.env rải rác trong code
module.exports = {
  port: parseInt(process.env.PORT) || 3000,
  mongoUri: process.env.MONGODB_URI,
  jwtSecret: process.env.JWT_SECRET,
  jwtExpiresIn: process.env.JWT_EXPIRES_IN || '15m',
  nodeEnv: process.env.NODE_ENV || 'development',
  isDev: process.env.NODE_ENV !== 'production'
}
```

---

### 21.9 Logging (Production)

```bash
npm install winston
```

```js
// src/config/logger.js
const winston = require('winston')

const logger = winston.createLogger({
  level: process.env.NODE_ENV === 'production' ? 'warn' : 'debug',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    process.env.NODE_ENV === 'production'
      ? winston.format.json()           // JSON dễ parse bằng log tools
      : winston.format.colorize({ all: true })
  ),
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' })
  ]
})

module.exports = logger

// Dùng trong app
const logger = require('./config/logger')
logger.info('Server started', { port: 3000 })
logger.error('Database error', { error: err.message, stack: err.stack })
logger.warn('Rate limit exceeded', { ip: req.ip, path: req.path })
```

---

### 21.10 Caching với Redis

```bash
npm install ioredis
```

```js
// src/config/redis.js
const Redis = require('ioredis')

const redis = new Redis({
  host: process.env.REDIS_HOST || 'localhost',
  port: 6379,
  password: process.env.REDIS_PASSWORD
})

redis.on('connect', () => console.log('Redis connected'))
redis.on('error', (err) => console.error('Redis error:', err))

module.exports = redis
```

```js
// Cache middleware — tái sử dụng cho nhiều route
const redis = require('../config/redis')

const cache = (ttlSeconds = 60) => async (req, res, next) => {
  const key = `cache:${req.originalUrl}`

  try {
    const cached = await redis.get(key)
    if (cached) {
      return res.json(JSON.parse(cached))
    }

    // Monkey-patch res.json để tự lưu cache
    const originalJson = res.json.bind(res)
    res.json = (data) => {
      redis.setex(key, ttlSeconds, JSON.stringify(data))
      return originalJson(data)
    }

    next()
  } catch {
    next()  // nếu Redis lỗi, bỏ qua cache, vẫn serve request
  }
}

// Dùng trong route
router.get('/products', cache(300), getProducts)  // cache 5 phút

// Xóa cache khi data thay đổi
const invalidateCache = async (pattern) => {
  const keys = await redis.keys(pattern)
  if (keys.length > 0) await redis.del(...keys)
}

// Sau khi update/delete product:
await invalidateCache('cache:/api/v1/products*')
```

**Redis lưu session / blacklist JWT:**
```js
// Blacklist token khi logout
const logout = async (req, res) => {
  const token = req.headers.authorization.split(' ')[1]
  const decoded = jwt.decode(token)
  const ttl = decoded.exp - Math.floor(Date.now() / 1000)

  if (ttl > 0) {
    await redis.setex(`blacklist:${token}`, ttl, '1')
  }

  res.json({ success: true, message: 'Đã đăng xuất' })
}

// Trong auth middleware — kiểm tra blacklist
const isBlacklisted = await redis.get(`blacklist:${token}`)
if (isBlacklisted) {
  return res.status(401).json({ success: false, message: 'Token đã bị thu hồi' })
}
```

---

### 21.11 Câu hỏi phỏng vấn Node.js lý thuyết

### Q: Node.js là gì? Tại sao dùng cho backend?
> Node.js là **JavaScript runtime** chạy trên V8 engine (của Chrome), cho phép chạy JS ngoài browser. Ưu điểm: **non-blocking I/O** xử lý nhiều request đồng thời tốt; một ngôn ngữ cho cả frontend + backend; ecosystem npm khổng lồ; phù hợp **I/O-heavy apps** (API server, real-time, microservices). Nhược điểm: không phù hợp CPU-intensive tasks (image processing, ML, heavy computation).

### Q: Event Loop là gì? Tại sao Node.js non-blocking?
> Event Loop là vòng lặp liên tục kiểm tra xem có callback nào cần chạy không. Khi gặp I/O (đọc file, gọi DB), Node.js đưa vào background và **không chờ**, tiếp tục chạy code tiếp. Khi I/O xong, callback được đưa vào queue, Event Loop lấy ra chạy. Nhờ vậy, 1 thread có thể xử lý nghìn request đồng thời — miễn là không block với code đồng bộ nặng.

### Q: Khi nào `async/await`, khi nào `Promise.all`?
> Dùng **`await` tuần tự** khi tác vụ sau phụ thuộc vào kết quả tác vụ trước (lấy user → lấy orders của user đó). Dùng **`Promise.all`** khi các tác vụ độc lập nhau — chạy song song, tiết kiệm thời gian (ví dụ lấy users + products cùng lúc). `Promise.allSettled` khi muốn biết kết quả hết, kể cả cái fail.

### Q: Sự khác nhau giữa `process.nextTick` và `setImmediate`?
> `process.nextTick` chạy **ngay sau code hiện tại**, trước cả Promise và bất kỳ I/O callback nào — ưu tiên cao nhất. `setImmediate` chạy **sau I/O callbacks** trong cùng vòng Event Loop. Trong thực tế dự án ít dùng trực tiếp, nhưng hay bị hỏi phỏng vấn.

### Q: Tại sao không nên làm việc CPU-heavy trong Node.js?
> Node.js chỉ có 1 thread cho JS. Code CPU-heavy (sort mảng triệu phần tử, resize ảnh, tính toán phức tạp) sẽ **block Event Loop**, khiến tất cả request khác bị treo. Giải pháp: dùng `worker_threads` để xử lý trong thread riêng, hoặc đẩy sang service khác (Python, Go).

### Q: Cluster giúp gì? Khác gì với `worker_threads`?
> **Cluster**: tạo nhiều **process** con, mỗi process chạy toàn bộ app trên 1 CPU core — scale theo chiều ngang, tăng throughput. **`worker_threads`**: tạo nhiều **thread** trong cùng 1 process — dùng để xử lý CPU-heavy trong background mà không block. Trong thực tế: dùng PM2 thay cluster thủ công, dùng `worker_threads` hoặc service riêng cho CPU tasks.

### Q: Làm sao bảo mật ứng dụng Node.js?
> (1) **Helmet** — set HTTP security headers, (2) **CORS** cấu hình đúng origin, (3) **Rate limiting** chống brute force, (4) **Validate input** với Joi (ngăn injection), (5) **Parameterized queries** / Mongoose (ngăn NoSQL injection), (6) **bcrypt** hash password (không lưu plaintext), (7) **JWT secret mạnh** + expiry ngắn, (8) **Không lộ stack trace** ra client, (9) **Cập nhật dependencies** thường xuyên (`npm audit`), (10) **HTTPS** trong production.

### Q: `npm install --save` khác `--save-dev` thế nào?
> `--save` (hoặc mặc định): ghi vào `dependencies` — packages cần thiết để **chạy** app trong production (express, mongoose...). `--save-dev`: ghi vào `devDependencies` — chỉ cần trong quá trình **phát triển/test** (nodemon, jest, eslint...). Khi deploy production, chạy `npm install --production` để bỏ qua devDependencies.

### Q: `package-lock.json` để làm gì? Có nên commit không?
> Lock file ghi **chính xác version** của tất cả dependencies (và sub-dependencies). Đảm bảo mọi người trong team và CI/CD cài cùng version → tránh lỗi "works on my machine". **Nên commit** `package-lock.json` vào git. Khi cài nên dùng `npm ci` (thay `npm install`) trong CI/CD để cài đúng theo lock file.

### Q: Làm sao graceful shutdown ứng dụng?
```js
// Xử lý khi nhận tín hiệu stop (Ctrl+C, PM2 restart, Docker stop)
process.on('SIGTERM', gracefulShutdown)
process.on('SIGINT', gracefulShutdown)

async function gracefulShutdown() {
  console.log('Shutting down gracefully...')
  // 1. Ngừng nhận request mới
  server.close(async () => {
    // 2. Chờ các request đang xử lý xong
    await mongoose.connection.close()  // 3. Đóng DB connection
    console.log('Server closed')
    process.exit(0)
  })
  // Timeout — force exit nếu quá lâu
  setTimeout(() => process.exit(1), 10000)
}
```

---

*Chúc bạn phỏng vấn thành công! 🎯*
