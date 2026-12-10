## 🔹 6. TESTING & HIỆU NĂNG

### 1. Những công cụ nào dùng để test ứng dụng React?
- **Jest**: framework test phổ biến, đi kèm với create-react-app.
- **React Testing Library (RTL)**: dùng để test UI theo hướng người dùng thật (user-focused).
- **Cypress**: test end-to-end (E2E), kiểm tra toàn bộ luồng của người dùng trong trình duyệt.
- **Vitest**: thay thế Jest, nhẹ hơn, dùng tốt trong dự án Vite.

### 2. Unit test, Integration test và E2E test là gì?
- **Unit test**: kiểm thử các hàm nhỏ, component đơn lẻ.
- **Integration test**: kiểm thử nhiều phần kết hợp với nhau (ví dụ: form nhập + xử lý).
- **End-to-End (E2E) test**: kiểm thử toàn bộ ứng dụng từ góc độ người dùng thật (login, điền form,...).

### 3. Cách viết test đơn giản cho component React?
```
import { render, screen } from '@testing-library/react';
import MyComponent from './MyComponent';

test('hiển thị tiêu đề', () => {
  render(<MyComponent />);
  expect(screen.getByText('Chào bạn')).toBeInTheDocument();
});
```
### 4. Làm sao để tối ưu hiệu năng trong React?
Tránh re-render không cần thiết:

Dùng React.memo để bọc component.

Dùng useMemo, useCallback để ghi nhớ giá trị/hàm.

Phân tách component lớn thành nhỏ hơn.

Lazy load (tải động) cho component ít dùng: React.lazy, Suspense.

Sử dụng Virtual List khi hiển thị nhiều phần tử (vd: react-window).

### 5. Tại sao cần đo hiệu năng? Công cụ gì hỗ trợ?
Đo để biết được bottleneck (nút cổ chai), giúp cải thiện trải nghiệm người dùng.

Dùng các công cụ như:

Chrome DevTools (tab Performance, Lighthouse)

React DevTools (tab Profiler)

Web Vitals để đo TTFB, LCP, FID...

### 6. Debounce và Throttle là gì?
Debounce: trì hoãn gọi hàm cho đến khi người dùng dừng hành động một khoảng thời gian nhất định.

Ví dụ: gõ tìm kiếm → đợi 300ms không gõ thêm thì mới gọi API.

Throttle: giới hạn tần suất gọi hàm trong một khoảng thời gian nhất định.

Ví dụ: chỉ xử lý scroll mỗi 500ms dù người dùng cuộn liên tục.

→ Cả hai đều giúp giảm số lần re-render hoặc gọi API quá mức.

## 🔹 6. TESTING & PERFORMANCE

### 1. What tools are commonly used to test React apps?
- **Jest**: a widely used JavaScript testing framework (default in create-react-app).
- **React Testing Library (RTL)**: user-focused testing, encourages testing UI like real users interact.
- **Cypress**: end-to-end (E2E) testing tool that runs tests in the browser.
- **Vitest**: a modern, fast alternative to Jest, works well with Vite.

### 2. What are Unit, Integration, and E2E tests?
- **Unit Test**: tests small, isolated units (e.g., a function or component).
- **Integration Test**: tests how different parts of the app work together (e.g., form + validation).
- **End-to-End (E2E) Test**: tests the full application flow from the user’s perspective (e.g., login, navigation).

### 3. Example of a basic test for a React component:
```
import { render, screen } from '@testing-library/react';
import MyComponent from './MyComponent';

test('renders greeting text', () => {
  render(<MyComponent />);
  expect(screen.getByText('Hello')).toBeInTheDocument();
});
```

### 4. How to optimize performance in React?
Avoid unnecessary re-renders:

Use React.memo to memoize components.

Use useMemo and useCallback to memoize values/functions.

Split large components into smaller ones.

Lazy load less-frequent components using React.lazy and Suspense.

Use virtual lists (e.g., with react-window) for rendering large data sets.

### 5. Why measure performance? What tools help?
To identify performance bottlenecks and improve user experience.

Tools:

Chrome DevTools: Performance and Lighthouse tabs.

React DevTools: Profiler tab shows render performance.

Web Vitals: monitor metrics like TTFB, LCP, FID, CLS, etc.

### 6. What are Debounce and Throttle?
Debounce: delays function execution until after a specified time has passed since the last event.

Example: wait 300ms after the user stops typing to send a search query.

Throttle: limits the function execution to once per time interval, regardless of how often the event occurs.

Example: handle scroll event only once every 500ms.

→ Both help reduce excessive re-renders or API calls.