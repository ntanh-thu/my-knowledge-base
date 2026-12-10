## 🔹 3. REACTJS - CƠ BẢN

### 1. React là gì? Virtual DOM là gì?
- **React** là thư viện JavaScript dùng để xây dựng giao diện người dùng (UI), đặc biệt là UI dạng component.
- **Virtual DOM** là bản sao nhẹ của DOM thật. Khi có thay đổi, React so sánh (diffing) giữa Virtual DOM cũ và mới, sau đó chỉ cập nhật phần thay đổi lên DOM thật giúp hiệu năng cao hơn.

### 2. Functional component và Class component khác nhau thế nào?
- **Functional component**: là hàm trả về JSX, đơn giản, dễ đọc, hỗ trợ Hook.
- **Class component**: sử dụng ES6 class, có lifecycle methods, cần `this` để truy cập state/props.
- Ngày nay, **functional component** + **Hook** là xu hướng chính.

### 3. State và Props khác nhau thế nào?
- **State**: dữ liệu nội bộ của component, có thể thay đổi trong component bằng `setState` hoặc `useState`.
- **Props**: dữ liệu được truyền từ component cha xuống component con, **không thể thay đổi** trong component con.

### 4. Các vòng đời (lifecycle methods) trong React là gì?
- Với **class component**:
  - `componentDidMount`: gọi sau khi component render lần đầu.
  - `componentDidUpdate`: gọi sau mỗi lần cập nhật.
  - `componentWillUnmount`: gọi trước khi component bị gỡ bỏ.
- Với **function component**: dùng `useEffect()` để xử lý các bước trên.

### 5. Controlled component vs Uncontrolled component là gì?
- **Controlled**: form element (input, select,...) được điều khiển qua state của React (`value`, `onChange`).
- **Uncontrolled**: form element dùng `ref` để truy cập giá trị DOM, không dùng state.

### 6. Keys trong React dùng để làm gì?
- Dùng để giúp React xác định phần tử nào thay đổi, thêm mới, hoặc bị xóa khi render danh sách.
- `key` nên là **giá trị duy nhất** cho từng item (`id` chứ không phải chỉ số index).

### 7. Prop drilling là gì? Giải pháp?
- **Prop drilling** xảy ra khi bạn phải truyền props qua nhiều component trung gian chỉ để đến được component con sâu phía dưới.
- Giải pháp:
  - **Context API**: chia sẻ dữ liệu giữa các component mà không cần truyền props.
  - **State management**: Redux, Zustand, Jotai,...


## 🔹 3. REACTJS – BASIC - ENGLISH VERSION

### 1. What is React? What is the Virtual DOM?
- **React** is a JavaScript library for building user interfaces using components.
- **Virtual DOM** is a lightweight copy of the real DOM. When state changes, React updates the Virtual DOM first, compares it with the previous version (diffing), then efficiently updates only the changed parts in the real DOM.

### 2. What is the difference between functional and class components?
- **Functional components** are functions that return JSX. They are simpler and support Hooks.
- **Class components** use ES6 classes, have lifecycle methods, and require `this` to access state/props.
- Functional components with Hooks are now the standard in modern React.

### 3. What is the difference between state and props?
- **State**: local data that can change over time within a component, managed with `useState` or `this.setState`.
- **Props**: data passed from a parent to a child component, read-only and cannot be modified by the receiving component.

### 4. What are React lifecycle methods?
- In **class components**:
  - `componentDidMount`: called after initial render.
  - `componentDidUpdate`: called after re-render.
  - `componentWillUnmount`: called before the component is removed.
- In **functional components**: use `useEffect()` to replicate lifecycle behavior.

### 5. What are controlled vs uncontrolled components?
- **Controlled**: form elements controlled by React state using `value` and `onChange`.
- **Uncontrolled**: form elements manage their own state in the DOM; accessed via `ref`.

### 6. What are keys used for in React?
- Keys help React identify which items in a list have changed, been added, or removed.
- A **key should be unique and stable**, ideally an ID, not the index.

### 7. What is prop drilling? How do you avoid it?
- **Prop drilling** is when props are passed through multiple intermediate components just to reach a deeply nested child.
- Solutions:
  - **Context API**: provides a way to share values between components without passing props manually.
  - **State management libraries**: Redux, Zustand, Jotai, etc.
