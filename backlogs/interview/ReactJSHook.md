## 🔹 4. REACTJS – HOOKS

### 1. Hook `useState` hoạt động như thế nào?
- `useState` là hook dùng để tạo state trong functional component.
- Cú pháp: `const [value, setValue] = useState(initialValue)`
- Khi `setValue` được gọi, component sẽ được re-render với giá trị mới.

### 2. `useEffect` có các dependency như thế nào?
- `useEffect` chạy sau khi component render.
- Có 3 cách sử dụng dependency:
  - Không có dependency → chạy sau **mỗi lần render**.
  - `[]` → chỉ chạy **một lần** sau khi component mount.
  - `[a, b]` → chỉ chạy lại khi `a` hoặc `b` thay đổi.

### 3. `useMemo` và `useCallback` dùng để làm gì?
- **`useMemo(fn, deps)`**: ghi nhớ **kết quả** trả về của hàm `fn` nếu `deps` không thay đổi → tránh tính toán lại không cần thiết.
- **`useCallback(fn, deps)`**: ghi nhớ **hàm** `fn` nếu `deps` không thay đổi → tránh tạo lại hàm mới trong mỗi render.
- Cả hai đều dùng để **tối ưu hiệu suất** component.

### 4. `useRef` là gì? Khi nào nên dùng?
- `useRef` trả về một object `{ current }` có thể giữ giá trị qua nhiều lần render mà không làm re-render lại component.
- Dùng để:
  - Truy cập trực tiếp DOM element.
  - Lưu trữ giá trị tạm (giống biến toàn cục trong component).

### 5. Custom hooks là gì? Lợi ích?
- **Custom hook** là một hàm bắt đầu bằng `use` và có thể sử dụng các hook khác bên trong.
- Dùng để **chia sẻ logic tái sử dụng** giữa nhiều component.
- Giúp code ngắn gọn, dễ bảo trì, tách biệt concerns.

## 🔹 4. REACTJS – HOOKS - ENGLISH VERSION

### 1. How does `useState` work?
- `useState` is a hook that allows you to add local state to a functional component.
- Syntax: `const [value, setValue] = useState(initialValue)`
- When `setValue` is called, the component re-renders with the new state value.

### 2. What are the different dependency usages in `useEffect`?
- `useEffect` runs after the component renders.
- Dependency patterns:
  - No dependencies → runs after **every render**.
  - `[]` → runs **only once**, after the initial render (componentDidMount).
  - `[a, b]` → runs only when `a` or `b` change.

### 3. What are `useMemo` and `useCallback` used for?
- **`useMemo(fn, deps)`**: memoizes the **result** of a computation to avoid recalculating unless `deps` change.
- **`useCallback(fn, deps)`**: memoizes the **function** itself to prevent unnecessary re-creations.
- Both are used for **performance optimization**, especially in large or frequently re-rendered components.

### 4. What is `useRef`? When should you use it?
- `useRef` returns a mutable object with a `.current` property.
- It persists across renders **without causing re-renders**.
- Use cases:
  - Accessing and manipulating DOM elements.
  - Storing temporary values (like a timeout ID or previous state).

### 5. What is a custom hook? What are its benefits?
- A **custom hook** is a reusable function that starts with `use` and can use other hooks inside it.
- Purpose: to **extract and reuse logic** across multiple components.
- Benefits:
  - Keeps components clean and focused.
  - Promotes DRY (Don’t Repeat Yourself) principles.
  - Makes testing and maintenance easier.
