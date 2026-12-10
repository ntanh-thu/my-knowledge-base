## 🔹 7. REDUX & QUẢN LÝ TRẠNG THÁI

### 1. Redux là gì? Dùng khi nào?
- **Redux** là một thư viện quản lý trạng thái toàn cục cho các ứng dụng JavaScript.
- Dùng khi:
  - Ứng dụng có nhiều component chia sẻ chung một state.
  - Quản lý trạng thái phức tạp (authentication, giỏ hàng, v.v).
  - Muốn dễ debug, kiểm soát luồng dữ liệu.

### 2. Các thành phần chính của Redux?
- **Store**: nơi lưu trữ trạng thái toàn bộ ứng dụng.
- **Actions**: object mô tả hành động muốn xảy ra (ví dụ: `{ type: 'ADD_TODO' }`).
- **Reducers**: hàm xử lý action và cập nhật state mới.
- **Dispatch**: gọi action để trigger reducer.

### 3. Redux Toolkit là gì?
- Là bộ công cụ chính thức của Redux giúp đơn giản hoá cú pháp và setup.
- Tính năng:
  - `createSlice()`: tạo reducer và actions nhanh gọn.
  - `configureStore()`: setup store nhanh chóng.
  - Tích hợp sẵn middleware như `redux-thunk`.

### 4. useSelector và useDispatch dùng để làm gì?
- `useSelector`: lấy dữ liệu từ Redux store trong component.
- `useDispatch`: gửi action để thay đổi state trong store.

```
const count = useSelector((state) => state.counter.value);
const dispatch = useDispatch();

dispatch(increment());
```

### 5. Sự khác biệt giữa Redux và Context API?
Tiêu chí	Redux	Context API
Mục đích chính	Quản lý trạng thái phức tạp	Chia sẻ dữ liệu đơn giản
Hỗ trợ middleware	Có (redux-thunk, saga)	Không
Cú pháp	Phức tạp hơn (nếu không dùng toolkit)	Đơn giản hơn
Khả năng mở rộng	Rất tốt	Có giới hạn hiệu năng nếu lạm dụng

### 6. Các thư viện quản lý state khác ngoài Redux?
Zustand: đơn giản, nhẹ, không cần boilerplate.

Recoil: do Facebook phát triển, gần với React hơn.

Jotai: atomic state, nhẹ, dễ dùng.

MobX: dùng nguyên lý lập trình phản ứng (reactive programming).

### 7. Redux Thunk là gì?
Middleware cho Redux giúp xử lý logic bất đồng bộ (như gọi API).

Cho phép dispatch function thay vì chỉ dispatch plain object.

```
const fetchUser = () => async (dispatch) => {
  const res = await fetch('/api/user');
  const data = await res.json();
  dispatch({ type: 'SET_USER', payload: data });
};
```

## 🔹 7. REDUX & STATE MANAGEMENT

### 1. What is Redux? When should you use it?
- **Redux** is a state management library for JavaScript applications.
- Useful when:
  - Multiple components need to share global state.
  - The state logic is complex (e.g., auth, cart, notifications).
  - You want a predictable state flow with debugging tools.

### 2. What are the core parts of Redux?
- **Store**: the global object that holds the entire state.
- **Actions**: plain objects that describe an event (`{ type: 'ADD_TODO' }`).
- **Reducers**: functions that take current state + action and return new state.
- **Dispatch**: function to trigger actions and update the state.

### 3. What is Redux Toolkit?
- The **official, recommended way** to write Redux logic.
- Features:
  - `createSlice()`: automatically generates reducers and actions.
  - `configureStore()`: sets up store with sensible defaults.
  - Built-in middleware like `redux-thunk`.

### 4. What do `useSelector` and `useDispatch` do?
- `useSelector`: allows a component to extract data from the Redux store.
- `useDispatch`: allows a component to dispatch an action.

```
const count = useSelector((state) => state.counter.value);
const dispatch = useDispatch();

dispatch(increment());
```

### 5. Redux vs Context API?
Feature	Redux	Context API
Purpose	Manage complex global state	Share simple global data
Middleware Support	Yes (redux-thunk, saga, etc)	No
Boilerplate	More (unless using Toolkit)	Less
Performance	Scales well	May cause re-renders if overused

### 6. Other popular state management libraries?
Zustand: minimalist and fast with a simple API.

Recoil: developed by Facebook, atom-based state model.

Jotai: atomic state management with better TypeScript support.

MobX: reactive state management with observables.

### 7. What is Redux Thunk?
A middleware that allows you to write async logic that interacts with Redux.

Enables dispatching functions (instead of plain objects).

```
const fetchUser = () => async (dispatch) => {
  const res = await fetch('/api/user');
  const data = await res.json();
  dispatch({ type: 'SET_USER', payload: data });
};
```