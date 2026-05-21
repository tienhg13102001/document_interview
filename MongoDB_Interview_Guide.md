# MongoDB - Tổng Hợp Kiến Thức Phỏng Vấn

---

## 1. MongoDB là gì?

MongoDB là **NoSQL database** dạng **document-oriented**, lưu trữ dữ liệu dưới dạng **BSON** (Binary JSON). Không có schema cố định (schema-less/flexible schema).

**So sánh với SQL:**
| SQL | MongoDB |
|-----|---------|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| JOIN | `$lookup` (Aggregation) |
| Primary Key | `_id` |

---

## 2. BSON vs JSON

- **JSON**: Text-based, human-readable
- **BSON**: Binary JSON — hỗ trợ thêm kiểu dữ liệu: `Date`, `ObjectId`, `Binary`, `Int32`, `Int64`, `Decimal128`...

```js
// ObjectId - tự sinh, unique, 12 bytes
{ _id: ObjectId("507f1f77bcf86cd799439011") }
```

---

## 3. CRUD Operations

### INSERT
```js
// Insert một document
db.users.insertOne({ name: "Alice", age: 25, city: "Hanoi" })

// Insert nhiều documents
db.users.insertMany([
  { name: "Bob", age: 30, city: "HCMC" },
  { name: "Charlie", age: 22, city: "Hanoi" }
])
```

### READ (Find)
```js
// Tìm tất cả
db.users.find()

// Tìm theo điều kiện
db.users.find({ city: "Hanoi" })

// Projection - chỉ lấy một số fields (1: lấy, 0: bỏ)
db.users.find({ city: "Hanoi" }, { name: 1, age: 1, _id: 0 })

// findOne
db.users.findOne({ name: "Alice" })
```

### UPDATE
```js
// updateOne
db.users.updateOne(
  { name: "Alice" },
  { $set: { age: 26, city: "HCMC" } }
)

// updateMany
db.users.updateMany(
  { city: "Hanoi" },
  { $set: { region: "North" } }
)

// upsert: nếu không tìm thấy thì insert
db.users.updateOne(
  { name: "Dave" },
  { $set: { age: 28 } },
  { upsert: true }
)
```

### DELETE
```js
// deleteOne
db.users.deleteOne({ name: "Charlie" })

// deleteMany
db.users.deleteMany({ city: "Hanoi" })
```

---

## 4. Query Operators

### Comparison
```js
db.users.find({ age: { $gt: 25 } })   // >
db.users.find({ age: { $gte: 25 } })  // >=
db.users.find({ age: { $lt: 30 } })   // <
db.users.find({ age: { $lte: 30 } })  // <=
db.users.find({ age: { $ne: 25 } })   // !=
db.users.find({ age: { $in: [25, 30] } })   // IN
db.users.find({ age: { $nin: [25, 30] } })  // NOT IN
```

### Logical
```js
// AND (ngầm định khi nhiều field)
db.users.find({ age: { $gt: 20 }, city: "Hanoi" })

// Explicit AND
db.users.find({ $and: [{ age: { $gt: 20 } }, { city: "Hanoi" }] })

// OR
db.users.find({ $or: [{ city: "Hanoi" }, { city: "HCMC" }] })

// NOT
db.users.find({ age: { $not: { $gt: 25 } } })

// NOR
db.users.find({ $nor: [{ city: "Hanoi" }, { city: "HCMC" }] })
```

### Element
```js
// Field tồn tại
db.users.find({ phone: { $exists: true } })

// Kiểm tra type
db.users.find({ age: { $type: "int" } })
```

### Array
```js
// Tìm document chứa phần tử trong array
db.users.find({ tags: "mongodb" })

// $all: chứa tất cả phần tử
db.users.find({ tags: { $all: ["mongodb", "nodejs"] } })

// $size: độ dài array
db.users.find({ tags: { $size: 3 } })

// $elemMatch: phần tử trong array thỏa nhiều điều kiện
db.orders.find({ items: { $elemMatch: { qty: { $gt: 5 }, price: { $lt: 100 } } } })
```

---

## 5. Update Operators

```js
$set      // Set giá trị field
$unset    // Xóa field
$inc      // Tăng/giảm số
$mul      // Nhân giá trị
$rename   // Đổi tên field
$push     // Thêm vào array
$pull     // Xóa khỏi array
$addToSet // Thêm vào array (nếu chưa có)
$pop      // Xóa phần tử đầu (-1) hoặc cuối (1) array

// Ví dụ
db.users.updateOne({ name: "Alice" }, { $inc: { age: 1 } })
db.users.updateOne({ name: "Alice" }, { $push: { tags: "expert" } })
db.users.updateOne({ name: "Alice" }, { $pull: { tags: "beginner" } })
db.users.updateOne({ name: "Alice" }, { $unset: { city: "" } })
```

---

## 6. Aggregation Pipeline

Pipeline là chuỗi các **stage** xử lý dữ liệu tuần tự.

```js
db.orders.aggregate([
  { $match: { status: "completed" } },           // Lọc
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } }, // Nhóm
  { $sort: { total: -1 } },                       // Sắp xếp
  { $limit: 5 }                                   // Giới hạn
])
```

### Các Stage quan trọng:

| Stage | Chức năng |
|-------|-----------|
| `$match` | Lọc documents (như WHERE) |
| `$group` | Nhóm + aggregate (như GROUP BY) |
| `$project` | Chọn/biến đổi fields (như SELECT) |
| `$sort` | Sắp xếp |
| `$limit` / `$skip` | Phân trang |
| `$lookup` | JOIN với collection khác |
| `$unwind` | Tách array thành nhiều documents |
| `$addFields` | Thêm fields mới |
| `$count` | Đếm |
| `$facet` | Multi-pipeline trong 1 stage |

### $lookup (JOIN)
```js
db.orders.aggregate([
  {
    $lookup: {
      from: "users",           // collection cần join
      localField: "userId",    // field bên orders
      foreignField: "_id",     // field bên users
      as: "userInfo"           // tên field kết quả
    }
  }
])
```

### $unwind
```js
// Document: { name: "Alice", tags: ["a", "b", "c"] }
db.users.aggregate([{ $unwind: "$tags" }])
// Kết quả: 3 documents với tags: "a", "b", "c"
```

### $group với các accumulator
```js
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      totalSales: { $sum: "$amount" },
      avgAmount: { $avg: "$amount" },
      maxAmount: { $max: "$amount" },
      minAmount: { $min: "$amount" },
      count: { $count: {} }
    }
  }
])
```

---

## 7. Indexes (Chỉ mục)

Index giúp **tăng tốc độ query**, nhưng **tốn RAM và chậm write**.

### Các loại Index:

```js
// Single Field Index
db.users.createIndex({ age: 1 })  // 1: ascending, -1: descending

// Compound Index
db.users.createIndex({ city: 1, age: -1 })

// Unique Index
db.users.createIndex({ email: 1 }, { unique: true })

// Text Index (full-text search)
db.articles.createIndex({ content: "text" })
db.articles.find({ $text: { $search: "mongodb tutorial" } })

// Wildcard Index
db.users.createIndex({ "metadata.$**": 1 })

// TTL Index (tự xóa sau thời gian)
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })

// Sparse Index (bỏ qua documents không có field)
db.users.createIndex({ phone: 1 }, { sparse: true })

// Xem indexes
db.users.getIndexes()

// Xóa index
db.users.dropIndex("age_1")
```

### explain() - Phân tích query
```js
db.users.find({ age: { $gt: 25 } }).explain("executionStats")
// Xem: COLLSCAN (scan toàn bộ) vs IXSCAN (dùng index)
```

---

## 8. Schema Design

### Embedding (nhúng) vs Referencing (tham chiếu)

**Embedding** - lưu dữ liệu liên quan trong cùng document:
```js
// User với embedded addresses
{
  _id: ObjectId("..."),
  name: "Alice",
  addresses: [
    { type: "home", city: "Hanoi", street: "123 ABC" },
    { type: "work", city: "HCMC", street: "456 XYZ" }
  ]
}
// Dùng khi: dữ liệu luôn được đọc cùng nhau, quan hệ 1-few
```

**Referencing** - lưu ID của document khác:
```js
// Order tham chiếu User
{
  _id: ObjectId("..."),
  userId: ObjectId("507f1f77bcf86cd799439011"),  // tham chiếu
  items: [...],
  total: 500000
}
// Dùng khi: dữ liệu lớn, nhiều-nhiều, cần update độc lập
```

### Nguyên tắc thiết kế Schema:
- **"How you read your data, that's how you model it"**
- Ưu tiên **embed** nếu dữ liệu luôn được đọc cùng nhau
- Dùng **reference** khi dữ liệu có thể grow unbounded hoặc cần share
- Document size limit: **16MB**

---

## 9. Transactions

MongoDB hỗ trợ **ACID transactions** từ v4.0 (multi-document, replica set) và v4.2 (sharded cluster).

```js
const session = db.getMongo().startSession()
session.startTransaction()

try {
  const usersCol = session.getDatabase("mydb").users
  const accountsCol = session.getDatabase("mydb").accounts

  usersCol.updateOne(
    { _id: userId },
    { $set: { status: "premium" } },
    { session }
  )

  accountsCol.updateOne(
    { userId: userId },
    { $inc: { balance: -100000 } },
    { session }
  )

  session.commitTransaction()
} catch (error) {
  session.abortTransaction()
  throw error
} finally {
  session.endSession()
}
```

---

## 10. Replication (Replica Set)

- **Replica Set** = 1 Primary + nhiều Secondary (thường 3 nodes)
- **Primary**: nhận tất cả write operations
- **Secondary**: sync dữ liệu từ Primary qua **oplog**
- **Automatic Failover**: nếu Primary down, Secondary tự bầu Primary mới

```
Primary  ←→  Secondary 1
    ↕              ↕
Secondary 2  ←→  (Arbiter - chỉ vote, không data)
```

**Read Preference:**
- `primary` (default): đọc từ Primary
- `secondary`: đọc từ Secondary
- `nearest`: đọc từ node gần nhất

---

## 11. Sharding (Horizontal Scaling)

Phân chia dữ liệu ra nhiều **shards** (máy chủ).

**Components:**
- **Shard**: lưu một phần dữ liệu
- **mongos**: router, điều hướng query đến đúng shard
- **Config Server**: lưu metadata về vị trí dữ liệu

**Shard Key** - field dùng để phân chia:
```js
// Bật sharding cho database
sh.enableSharding("mydb")

// Tạo shard key
sh.shardCollection("mydb.orders", { customerId: 1 })

// Hashed sharding (phân phối đều hơn)
sh.shardCollection("mydb.logs", { _id: "hashed" })
```

---

## 12. Mongoose (ODM cho Node.js)

```js
const mongoose = require('mongoose')

// Connect
mongoose.connect('mongodb://localhost:27017/mydb')

// Define Schema
const userSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  email: { type: String, required: true, unique: true, lowercase: true },
  age: { type: Number, min: 0, max: 120 },
  tags: [String],
  createdAt: { type: Date, default: Date.now }
})

// Middleware (pre/post hooks)
userSchema.pre('save', async function(next) {
  // Hash password trước khi save
  if (this.isModified('password')) {
    this.password = await bcrypt.hash(this.password, 10)
  }
  next()
})

// Virtual field
userSchema.virtual('fullName').get(function() {
  return `${this.firstName} ${this.lastName}`
})

// Model
const User = mongoose.model('User', userSchema)

// CRUD
const user = new User({ name: 'Alice', email: 'alice@example.com', age: 25 })
await user.save()

const users = await User.find({ age: { $gt: 20 } }).sort({ name: 1 }).limit(10)
await User.findByIdAndUpdate(id, { $set: { age: 26 } }, { new: true })
await User.findByIdAndDelete(id)
```

---

## 13. Performance Best Practices

1. **Luôn dùng Index** cho các field thường query
2. **Compound Index** - thứ tự field quan trọng: **ESR Rule** (Equality → Sort → Range)
3. **Projection** - chỉ lấy fields cần thiết
4. **Limit** kết quả khi có thể
5. **Avoid `$where`** - dùng JavaScript trong query, rất chậm
6. **Avoid large documents** - giữ document size nhỏ
7. **Use aggregation** thay vì xử lý data ở application layer
8. **Connection pooling** - tái sử dụng connection

```js
// ESR Rule ví dụ
// Query: { status: "active", age: { $gt: 25 } } với sort age
db.users.createIndex({ status: 1, age: 1 })  // Đúng: Equality (status) → Range+Sort (age)
```

---

## 14. Câu hỏi phỏng vấn thường gặp

### Q: MongoDB khác SQL ở điểm gì?
> MongoDB là NoSQL, schema-less, document-oriented. Không hỗ trợ JOIN native (dùng $lookup). Scale horizontal tốt hơn. Phù hợp dữ liệu không đồng nhất, thay đổi nhanh.

### Q: Khi nào dùng Embedding, khi nào dùng Referencing?
> **Embed** khi: 1-1, 1-few, dữ liệu luôn đọc cùng nhau, không cần share.  
> **Reference** khi: 1-many (unbounded), many-many, dữ liệu cần cập nhật độc lập, document lớn.

### Q: Index ảnh hưởng như thế nào đến performance?
> Index tăng tốc READ nhưng làm chậm WRITE và tốn RAM. Nên tạo index dựa trên query pattern thực tế. Dùng `explain()` để kiểm tra.

### Q: MongoDB có ACID không?
> Có từ v4.0. Single-document operations luôn atomic. Multi-document transactions được hỗ trợ trên Replica Set và Sharded Cluster (v4.2+).

### Q: Giải thích Aggregation Pipeline?
> Là chuỗi các stage xử lý documents tuần tự. Mỗi stage nhận output từ stage trước. Hiệu quả hơn MapReduce, hỗ trợ nhiều operations: filter, group, join, transform.

### Q: Replica Set vs Sharding?
> **Replica Set**: High Availability, Failover, Read Scaling — **dữ liệu giống nhau** trên các node.  
> **Sharding**: Horizontal Scaling — **dữ liệu được chia nhỏ** trên nhiều shards.

### Q: ObjectId gồm những gì?
> 12 bytes: 4 bytes timestamp + 5 bytes random (machine + process) + 3 bytes incrementing counter. Nên luôn tăng dần theo thời gian.

### Q: $lookup có thể thay thế JOIN hoàn toàn không?
> Không hoàn toàn. `$lookup` tốt cho occasional join nhưng không hiệu quả như SQL JOIN khi cần thường xuyên. Nếu cần JOIN nhiều, có thể nên xem xét thiết kế lại schema hoặc dùng RDBMS.

### Q: Wildcard Index là gì?
> Index trên tất cả fields hoặc sub-fields của một document. Hữu ích khi query pattern không cố định. Tốn nhiều tài nguyên hơn index thông thường.

### Q: Capped Collection là gì?
> Collection có kích thước cố định, khi đầy sẽ ghi đè document cũ nhất (FIFO). Dùng cho logging, caching.
```js
db.createCollection("logs", { capped: true, size: 10485760, max: 1000 })
```

---

## 15. Ví dụ thực tế - E-commerce

```js
// Schema design cho E-commerce

// Products Collection
{
  _id: ObjectId("..."),
  name: "iPhone 15",
  price: 25000000,
  category: "electronics",
  tags: ["smartphone", "apple"],
  specs: {
    storage: "128GB",
    color: "Black"
  },
  stock: 50,
  createdAt: new Date()
}

// Orders Collection
{
  _id: ObjectId("..."),
  userId: ObjectId("..."),  // reference to users
  items: [                   // embedded
    {
      productId: ObjectId("..."),
      name: "iPhone 15",      // denormalize tên để không cần lookup
      quantity: 1,
      price: 25000000
    }
  ],
  total: 25000000,
  status: "pending",
  shippingAddress: {          // embedded vì chỉ dùng ở đây
    street: "123 Nguyen Hue",
    city: "HCMC"
  },
  createdAt: new Date()
}

// Query: Doanh thu theo tháng
db.orders.aggregate([
  { $match: { status: "completed" } },
  {
    $group: {
      _id: {
        year: { $year: "$createdAt" },
        month: { $month: "$createdAt" }
      },
      revenue: { $sum: "$total" },
      orderCount: { $count: {} }
    }
  },
  { $sort: { "_id.year": -1, "_id.month": -1 } }
])

// Index cho orders
db.orders.createIndex({ userId: 1, createdAt: -1 })
db.orders.createIndex({ status: 1, createdAt: -1 })
```

---

*Chúc bạn phỏng vấn thành công! 🎯*
