# React.js - Tổng Hợp Kiến Thức Phỏng Vấn

---

## 1. React là gì?

React là **JavaScript library** (không phải framework) để xây dựng **UI** dựa trên **component**. Được phát triển bởi Meta.

**Đặc điểm chính:**
- **Component-based** — chia UI thành các components tái sử dụng
- **Virtual DOM** — tăng hiệu năng render
- **Declarative** — mô tả UI trông như thế nào, không phải làm thế nào
- **Unidirectional data flow** — dữ liệu chảy một chiều (parent → child)

---

## 2. Virtual DOM

**Real DOM** manipulation rất chậm vì trigger reflow/repaint của browser.

**Virtual DOM** là bản sao JavaScript của DOM (lightweight object).

### Quá trình:
1. State thay đổi → React tạo **Virtual DOM mới**
2. **Diffing** — so sánh Virtual DOM mới vs cũ (**Reconciliation**)
3. Tính toán **minimal changes** cần thiết
4. **Batch update** vào Real DOM (chỉ update phần thay đổi)

```
State Change
     ↓
New Virtual DOM
     ↓
Diff (Reconciliation với Fiber algorithm)
     ↓
Minimal Real DOM Update
```

---

## 3. JSX

JSX là **syntactic sugar** cho `React.createElement()`.

```jsx
// JSX
const element = <h1 className="title">Hello, {name}!</h1>

// Được compile thành:
const element = React.createElement('h1', { className: 'title' }, `Hello, ${name}!`)
```

**Lưu ý JSX:**
- `class` → `className`, `for` → `htmlFor`
- Mọi tag phải đóng: `<br />`, `<img />`
- Chỉ return 1 root element (hoặc dùng `<>...</>` Fragment)
- Expression trong `{}`, không dùng `if` — dùng ternary hoặc `&&`

---

## 4. Components

### Function Component (hiện đại, được khuyến dùng)
```jsx
const UserCard = ({ name, age, onClick }) => {
  return (
    <div className="card" onClick={onClick}>
      <h2>{name}</h2>
      <p>Age: {age}</p>
    </div>
  )
}

// Sử dụng
<UserCard name="Alice" age={25} onClick={() => console.log('clicked')} />
```

### Class Component (legacy)
```jsx
class UserCard extends React.Component {
  render() {
    const { name, age } = this.props
    return (
      <div>
        <h2>{name}</h2>
        <p>Age: {age}</p>
      </div>
    )
  }
}
```

---

## 5. Props vs State

| | Props | State |
|---|---|---|
| Nguồn | Từ component cha | Nội bộ component |
| Thay đổi | Không (readonly) | Có (qua setter) |
| Mục đích | Truyền dữ liệu xuống | Lưu trữ dữ liệu động |

```jsx
// Props - nhận từ cha, không được mutate
const Greeting = ({ name = 'World' }) => <h1>Hello, {name}!</h1>

// State - nội bộ, thay đổi qua setter → trigger re-render
const Counter = () => {
  const [count, setCount] = useState(0)

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
      <button onClick={() => setCount(prev => prev - 1)}>-</button>
    </div>
  )
}
```

---

## 6. Hooks

### useState
```jsx
const [state, setState] = useState(initialValue)

// Functional update (dùng khi new state phụ thuộc old state)
setState(prev => prev + 1)

// Object state
const [user, setUser] = useState({ name: '', age: 0 })
setUser(prev => ({ ...prev, name: 'Alice' })) // phải spread để không mất fields khác
```

### useEffect
```jsx
// Không có deps: chạy sau EVERY render
useEffect(() => { console.log('render') })

// Deps rỗng []: chạy 1 lần sau mount (componentDidMount)
useEffect(() => {
  fetchData()
}, [])

// Có deps: chạy khi deps thay đổi
useEffect(() => {
  document.title = `Count: ${count}`
}, [count])

// Cleanup (componentWillUnmount)
useEffect(() => {
  const timer = setInterval(() => console.log('tick'), 1000)
  return () => clearInterval(timer) // cleanup
}, [])

// Fetch data pattern
useEffect(() => {
  let cancelled = false
  const fetchUser = async () => {
    const data = await getUser(userId)
    if (!cancelled) setUser(data)
  }
  fetchUser()
  return () => { cancelled = true }
}, [userId])
```

### useContext
```jsx
// Tạo context
const ThemeContext = createContext('light')

// Provider (cha)
const App = () => (
  <ThemeContext.Provider value="dark">
    <Toolbar />
  </ThemeContext.Provider>
)

// Consumer (cháu, không cần truyền qua từng cấp)
const Button = () => {
  const theme = useContext(ThemeContext)
  return <button className={theme}>Click</button>
}
```

### useReducer
```jsx
// Dùng khi state phức tạp hoặc nhiều action liên quan
const initialState = { count: 0, step: 1 }

const reducer = (state, action) => {
  switch (action.type) {
    case 'INCREMENT': return { ...state, count: state.count + state.step }
    case 'DECREMENT': return { ...state, count: state.count - state.step }
    case 'SET_STEP':  return { ...state, step: action.payload }
    case 'RESET':     return initialState
    default: return state
  }
}

const Counter = () => {
  const [state, dispatch] = useReducer(reducer, initialState)
  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'INCREMENT' })}>+</button>
      <button onClick={() => dispatch({ type: 'SET_STEP', payload: 5 })}>Step 5</button>
    </div>
  )
}
```

### useRef
```jsx
const MyComponent = () => {
  // 1. Truy cập DOM element trực tiếp
  const inputRef = useRef(null)
  const focusInput = () => inputRef.current.focus()

  // 2. Lưu giá trị không trigger re-render (mutable)
  const renderCount = useRef(0)
  useEffect(() => { renderCount.current += 1 })

  // 3. Lưu previous value
  const prevCount = useRef(count)
  useEffect(() => { prevCount.current = count }, [count])

  return <input ref={inputRef} />
}
```

### useMemo & useCallback
```jsx
// useMemo - memoize giá trị tính toán nặng
const expensiveValue = useMemo(() => {
  return computeExpensiveValue(a, b)
}, [a, b]) // chỉ tính lại khi a hoặc b thay đổi

// useCallback - memoize function (tránh tạo function mới mỗi render)
const handleClick = useCallback(() => {
  doSomething(a, b)
}, [a, b])

// Khi nào dùng?
// - useMemo: tính toán nặng (sort/filter list lớn, heavy computation)
// - useCallback: pass function vào child component đã được React.memo
// ĐỪNG lạm dụng — memoization cũng có cost
```

### Custom Hook
```jsx
// Tái sử dụng logic có state
const useFetch = (url) => {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(null)

  useEffect(() => {
    const controller = new AbortController()

    const fetchData = async () => {
      try {
        setLoading(true)
        const res = await fetch(url, { signal: controller.signal })
        if (!res.ok) throw new Error(`HTTP error! status: ${res.status}`)
        const json = await res.json()
        setData(json)
      } catch (err) {
        if (err.name !== 'AbortError') setError(err.message)
      } finally {
        setLoading(false)
      }
    }

    fetchData()
    return () => controller.abort()
  }, [url])

  return { data, loading, error }
}

// Sử dụng
const UserList = () => {
  const { data: users, loading, error } = useFetch('/api/users')
  if (loading) return <Spinner />
  if (error) return <p>Error: {error}</p>
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>
}
```

---

## 7. Component Lifecycle

```
Mount:   constructor → render → DOM update → useEffect([], ...)
Update:  render → DOM update → useEffect([deps], ...)
Unmount: cleanup của useEffect
```

### Mapping Class → Hooks:
| Class Lifecycle | Hook tương đương |
|---|---|
| `componentDidMount` | `useEffect(() => {}, [])` |
| `componentDidUpdate` | `useEffect(() => {}, [deps])` |
| `componentWillUnmount` | `return () => {}` trong useEffect |
| `shouldComponentUpdate` | `React.memo`, `useMemo` |

---

## 8. Performance Optimization

### React.memo
```jsx
// Tránh re-render khi props không đổi
const UserCard = React.memo(({ name, age }) => {
  console.log('Rendering UserCard')
  return <div>{name} - {age}</div>
})

// Custom comparison
const UserCard = React.memo(({ user }) => {
  return <div>{user.name}</div>
}, (prevProps, nextProps) => {
  return prevProps.user.id === nextProps.user.id // true = skip render
})
```

### Lazy Loading & Code Splitting
```jsx
const LazyComponent = React.lazy(() => import('./HeavyComponent'))

const App = () => (
  <Suspense fallback={<div>Loading...</div>}>
    <LazyComponent />
  </Suspense>
)
```

### Key trong lists
```jsx
// ĐÚNG: key unique và stable
{users.map(user => <UserCard key={user.id} user={user} />)}

// SAI: dùng index làm key khi list có thể thay đổi thứ tự
{users.map((user, index) => <UserCard key={index} user={user} />)}
```

### Tại sao key quan trọng?
> Key giúp React xác định element nào thay đổi/thêm/xóa trong Reconciliation. Key không stable (dùng index) gây bug khi reorder.

---

## 9. State Management

### Context API + useReducer (nhỏ/vừa)
```jsx
const StateContext = createContext()
const DispatchContext = createContext()

const AppProvider = ({ children }) => {
  const [state, dispatch] = useReducer(reducer, initialState)
  return (
    <StateContext.Provider value={state}>
      <DispatchContext.Provider value={dispatch}>
        {children}
      </DispatchContext.Provider>
    </StateContext.Provider>
  )
}

// Custom hooks để dùng
export const useAppState = () => useContext(StateContext)
export const useAppDispatch = () => useContext(DispatchContext)
```

### Redux Toolkit (lớn)
```jsx
import { createSlice, configureStore } from '@reduxjs/toolkit'

// Slice
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: state => { state.value += 1 }, // Immer cho phép mutate trực tiếp
    decrement: state => { state.value -= 1 },
    incrementByAmount: (state, action) => { state.value += action.payload }
  }
})

export const { increment, decrement, incrementByAmount } = counterSlice.actions

// Store
const store = configureStore({ reducer: { counter: counterSlice.reducer } })

// Trong component
import { useSelector, useDispatch } from 'react-redux'
const Counter = () => {
  const count = useSelector(state => state.counter.value)
  const dispatch = useDispatch()
  return (
    <button onClick={() => dispatch(increment())}>Count: {count}</button>
  )
}
```

### Zustand (lightweight alternative)
```jsx
import { create } from 'zustand'

const useStore = create((set) => ({
  count: 0,
  increment: () => set(state => ({ count: state.count + 1 })),
  reset: () => set({ count: 0 })
}))

const Counter = () => {
  const { count, increment } = useStore()
  return <button onClick={increment}>{count}</button>
}
```

---

## 10. React Router v6

```jsx
import { BrowserRouter, Routes, Route, Link, useNavigate, useParams } from 'react-router-dom'

// Setup
const App = () => (
  <BrowserRouter>
    <nav>
      <Link to="/">Home</Link>
      <Link to="/users">Users</Link>
    </nav>
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/users" element={<UserList />} />
      <Route path="/users/:id" element={<UserDetail />} />
      <Route path="*" element={<NotFound />} />
    </Routes>
  </BrowserRouter>
)

// Nested routes
<Route path="/dashboard" element={<Dashboard />}>
  <Route index element={<Overview />} />
  <Route path="settings" element={<Settings />} />
</Route>

// useParams, useNavigate
const UserDetail = () => {
  const { id } = useParams()
  const navigate = useNavigate()
  return (
    <div>
      <p>User ID: {id}</p>
      <button onClick={() => navigate(-1)}>Back</button>
      <button onClick={() => navigate('/users', { replace: true })}>Users</button>
    </div>
  )
}

// Protected Route
const ProtectedRoute = ({ children }) => {
  const { isAuthenticated } = useAuth()
  return isAuthenticated ? children : <Navigate to="/login" replace />
}
```

---

## 11. Forms

### Controlled Components
```jsx
const LoginForm = () => {
  const [formData, setFormData] = useState({ email: '', password: '' })

  const handleChange = (e) => {
    const { name, value } = e.target
    setFormData(prev => ({ ...prev, [name]: value }))
  }

  const handleSubmit = async (e) => {
    e.preventDefault()
    await login(formData)
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        required
      />
      <input
        name="password"
        type="password"
        value={formData.password}
        onChange={handleChange}
        required
        minLength={8}
      />
      <button type="submit">Login</button>
    </form>
  )
}
```

### React Hook Form (thực tế)
```jsx
import { useForm } from 'react-hook-form'

const LoginForm = () => {
  const { register, handleSubmit, formState: { errors } } = useForm()

  const onSubmit = (data) => console.log(data)

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register('email', {
          required: 'Email là bắt buộc',
          pattern: { value: /\S+@\S+\.\S+/, message: 'Email không hợp lệ' }
        })}
      />
      {errors.email && <p>{errors.email.message}</p>}

      <input
        type="password"
        {...register('password', {
          required: 'Password là bắt buộc',
          minLength: { value: 8, message: 'Tối thiểu 8 ký tự' }
        })}
      />
      {errors.password && <p>{errors.password.message}</p>}

      <button type="submit">Login</button>
    </form>
  )
}
```

---

## 12. Error Boundary

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false, error: null }

  static getDerivedStateFromError(error) {
    return { hasError: true, error }
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo)
    // Log to Sentry, etc.
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong: {this.state.error?.message}</h2>
    }
    return this.props.children
  }
}

// Sử dụng (Error Boundary chỉ là Class component)
<ErrorBoundary>
  <App />
</ErrorBoundary>
```

---

## 13. Data Fetching Patterns

### React Query (TanStack Query) - best practice
```jsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'

// Query
const UserList = () => {
  const { data: users, isLoading, error } = useQuery({
    queryKey: ['users'],
    queryFn: () => fetch('/api/users').then(r => r.json()),
    staleTime: 5 * 60 * 1000, // 5 phút
  })

  if (isLoading) return <Spinner />
  if (error) return <p>Error!</p>
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>
}

// Mutation
const CreateUser = () => {
  const queryClient = useQueryClient()
  const mutation = useMutation({
    mutationFn: (data) => fetch('/api/users', { method: 'POST', body: JSON.stringify(data) }),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] }) // refetch users list
    }
  })

  return <button onClick={() => mutation.mutate({ name: 'Alice' })}>Create</button>
}
```

---

## 14. TypeScript với React

```tsx
// Props types
interface ButtonProps {
  label: string
  onClick: () => void
  variant?: 'primary' | 'secondary'
  disabled?: boolean
  children?: React.ReactNode
}

const Button: React.FC<ButtonProps> = ({ label, onClick, variant = 'primary', disabled = false }) => (
  <button className={`btn btn-${variant}`} onClick={onClick} disabled={disabled}>
    {label}
  </button>
)

// useState với type
const [user, setUser] = useState<User | null>(null)
const [users, setUsers] = useState<User[]>([])

// useRef
const inputRef = useRef<HTMLInputElement>(null)

// Event types
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {}
const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {}
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {}
```

---

## 15. Testing

```jsx
// React Testing Library + Jest
import { render, screen, fireEvent, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

describe('Counter', () => {
  it('renders initial count', () => {
    render(<Counter />)
    expect(screen.getByText('Count: 0')).toBeInTheDocument()
  })

  it('increments on button click', async () => {
    const user = userEvent.setup()
    render(<Counter />)
    await user.click(screen.getByRole('button', { name: '+' }))
    expect(screen.getByText('Count: 1')).toBeInTheDocument()
  })
})

// Mock fetch
jest.mock('../api', () => ({
  getUsers: jest.fn().mockResolvedValue([{ id: 1, name: 'Alice' }])
}))

it('displays users', async () => {
  render(<UserList />)
  expect(screen.getByText('Loading...')).toBeInTheDocument()
  await waitFor(() => {
    expect(screen.getByText('Alice')).toBeInTheDocument()
  })
})
```

---

## 16. Câu hỏi phỏng vấn thường gặp

### Q: Virtual DOM hoạt động thế nào?
> React tạo Virtual DOM (JS objects). Khi state/props thay đổi, React tạo Virtual DOM mới, diff với cái cũ (Reconciliation), tính minimal changes, rồi batch update Real DOM. Giảm số lần thao tác DOM đắt tiền.

### Q: useMemo vs useCallback?
> `useMemo` memoize **giá trị** (kết quả tính toán). `useCallback` memoize **function** (tránh tạo function mới mỗi render). Cả hai chỉ hữu ích khi dependency không đổi thường xuyên và cost thực sự đáng để memoize.

### Q: Khi nào component re-render?
> 1. State thay đổi (`setState`) 2. Props thay đổi 3. Context thay đổi 4. Parent re-render (dù props không đổi — trừ khi dùng `React.memo`)

### Q: useEffect cleanup function là gì?
> Function return trong useEffect, chạy trước khi: (1) component unmount, (2) effect chạy lại (trước lần chạy tiếp theo). Dùng để clear timer, cancel request, remove event listener, tránh memory leak.

### Q: Controlled vs Uncontrolled components?
> **Controlled**: giá trị input được quản lý bởi React state — single source of truth. **Uncontrolled**: giá trị lưu trong DOM, truy cập qua `ref`. Controlled được khuyến dùng vì dễ validate và predict.

### Q: Context API vs Redux?
> **Context**: built-in, đơn giản, phù hợp state ít thay đổi (theme, auth, locale). Re-render tất cả consumers khi value thay đổi.
> **Redux**: predictable, DevTools mạnh, phù hợp app phức tạp. Redux Toolkit giảm boilerplate nhiều.

### Q: React Fiber là gì?
> Fiber là kiến trúc reconciliation được viết lại từ React 16. Cho phép **chia nhỏ work** thành units, **pause/resume/abort** rendering, hỗ trợ **concurrent features** (Suspense, useTransition). Cải thiện performance cho animations và interactions.

### Q: Hooks rules là gì?
> 1. Chỉ gọi Hooks ở **top level** (không trong if, loop, nested functions)
> 2. Chỉ gọi Hooks trong **React function components** hoặc **custom hooks**
> Lý do: React dựa vào thứ tự gọi Hooks để liên kết state với component.

### Q: Sự khác biệt giữa `state` và `ref`?
> `state` thay đổi trigger **re-render**. `ref` thay đổi **không trigger re-render**. Dùng `ref` để lưu giá trị mutable cần persist qua renders mà không cần UI update (timer ID, previous value, DOM reference).

### Q: Làm thế nào tránh prop drilling?
> 1. **Context API** — truyền data qua component tree không qua props
> 2. **Component composition** — truyền component/children thay vì data
> 3. **State management** (Redux, Zustand) — global store
> 4. **Custom hooks** — share logic có state

---

## 17. React 18+ Features

```jsx
// Concurrent Mode (default trong React 18)
import { createRoot } from 'react-dom/client'
createRoot(document.getElementById('root')).render(<App />)

// useTransition - mark update as non-urgent
const [isPending, startTransition] = useTransition()
const handleSearch = (value) => {
  setInputValue(value) // urgent update (input responsive)
  startTransition(() => {
    setSearchQuery(value) // non-urgent (có thể defer)
  })
}

// useDeferredValue - defer re-render của component
const deferredQuery = useDeferredValue(query)
// component dùng deferredQuery render sau, không block UI

// Automatic Batching - React 18 tự batch tất cả updates
setTimeout(() => {
  setA(1)
  setB(2) // React 18: chỉ re-render 1 lần (trước đây: 2 lần)
}, 100)

// Suspense với data fetching (cùng với React Query/framework)
<Suspense fallback={<Loading />}>
  <UserProfile userId={id} />
</Suspense>
```

---

*Chúc bạn phỏng vấn thành công! 🎯*
