## 🔹 5. REACTJS – NÂNG CAO

### 1. Context API là gì? Khi nào nên dùng?
- **Context API** giúp chia sẻ dữ liệu giữa các component mà không cần truyền props qua nhiều cấp.
- Dùng khi:
  - Dữ liệu cần chia sẻ toàn ứng dụng (theme, user, language, v.v.)
  - Tránh **prop drilling** (truyền props lòng vòng)

### 2. HOC (Higher Order Component) là gì?
- HOC là một hàm nhận vào một component và trả về một component mới đã được “bọc” thêm logic hoặc props.
- Mục tiêu: tái sử dụng logic giữa các component.
- Ví dụ: `withAuth(Component)` – bọc component để kiểm tra đăng nhập.

### 3. React Router hoạt động như thế nào?
- Là thư viện giúp định tuyến (routing) trong SPA (Single Page Application).
- Dùng `<Route>`, `<Link>`, `<Navigate>` để điều hướng.
- Cung cấp context URL cho các component để hiển thị nội dung tương ứng.

### 4. Error boundaries là gì? Dùng khi nào?
- Là các component đặc biệt trong React class dùng để “bắt” lỗi JavaScript **trong cây con của component**.
- Sử dụng `componentDidCatch(error, info)` và `getDerivedStateFromError()`.
- Dùng để:
  - Hiển thị UI fallback khi lỗi xảy ra
  - Không làm crash toàn bộ ứng dụng

### 5. SSR vs CSR là gì?
- **CSR (Client-Side Rendering)**: render giao diện hoàn toàn trong trình duyệt (React điển hình).
- **SSR (Server-Side Rendering)**: render HTML sẵn từ server, trình duyệt chỉ tải về và hiển thị.
- SSR thường dùng với Next.js – cải thiện SEO, tốc độ tải lần đầu.

### 6. Reconciliation trong React là gì?
- Là quá trình so sánh giữa Virtual DOM mới và cũ để tìm ra sự khác biệt.
- React chỉ cập nhật phần thực sự thay đổi – giúp tối ưu hiệu năng.

### 7. React Fiber là gì?
- Là kiến trúc mới của React từ phiên bản 16.
- Cho phép render **có thể bị gián đoạn** và tiếp tục lại sau, giúp tăng hiệu năng với UI phức tạp.
- Mục tiêu: hỗ trợ animation mượt, phân chia công việc thành từng “unit of work”.

## 🔹 5. REACTJS – ADVANCED - ENGLISH VERSION

### 1. What is the Context API? When should it be used?
- The **Context API** allows data to be shared across components without prop drilling.
- Use cases:
  - Global states like theme, authentication, language settings.
  - When multiple components need access to the same data.

### 2. What is a Higher Order Component (HOC)?
- A **HOC** is a function that takes a component and returns a new component with enhanced behavior or added props.
- Purpose: to reuse logic between components.
- Example: `withAuth(Component)` wraps a component to handle authentication logic.

### 3. How does React Router work?
- React Router is a library for routing in Single Page Applications (SPA).
- Uses components like `<Route>`, `<Link>`, and `<Navigate>` to manage navigation.
- It provides the current URL context and renders the component that matches the route.

### 4. What are Error Boundaries? When to use them?
- Error boundaries are **class components** that catch JavaScript errors in their child component tree.
- Implemented using `componentDidCatch(error, info)` and `getDerivedStateFromError()`.
- Use cases:
  - Displaying fallback UI instead of crashing the entire app.
  - Logging or reporting runtime errors.

### 5. What is SSR vs CSR?
- **CSR (Client-Side Rendering)**: the app renders completely in the browser (standard React).
- **SSR (Server-Side Rendering)**: HTML is rendered on the server and sent to the client.
- SSR is commonly used with **Next.js** for better SEO and faster initial load times.

### 6. What is Reconciliation in React?
- Reconciliation is the process React uses to compare the current Virtual DOM with the previous one.
- React updates only the changed parts in the real DOM, making rendering efficient.

### 7. What is React Fiber?
- **React Fiber** is the new reconciliation engine introduced in React 16.
- It enables **interruptible rendering**, breaking work into smaller units.
- Goals:
  - Improve performance.
  - Enable features like time slicing, better animations, and responsiveness in complex UIs.
