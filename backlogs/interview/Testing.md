## 🔹 11. TESTING TRONG REACT

### 1. Tại sao cần viết test?
- Đảm bảo ứng dụng hoạt động đúng như kỳ vọng.
- Giúp refactor code mà không lo phá vỡ tính năng.
- Tăng độ tin cậy, giảm bug khi deploy.
- Tự động kiểm tra thay vì test tay thủ công.

---

### 2. Các loại test trong frontend?
- **Unit Test**: kiểm tra một function/component nhỏ riêng lẻ.
- **Integration Test**: kiểm tra sự phối hợp giữa nhiều phần.
- **E2E Test (End-to-End)**: giả lập hành vi người dùng thực tế (nhấn nút, nhập form…).

---

### 3. Thư viện test phổ biến cho React?
- **Jest**: test runner mạnh mẽ (viết unit/integration test).
- **React Testing Library (RTL)**: kiểm tra component dựa trên hành vi người dùng.
- **Cypress**: dùng cho end-to-end test.
- **Vitest**: thay thế Jest cho các dự án dùng Vite.

---

### 4. React Testing Library là gì?
- Thư viện kiểm thử component React theo cách **gần giống cách người dùng sử dụng**.
- Ưu tiên **truy cập qua text**, role, placeholder thay vì `id`/`class`.

```
render(<LoginForm />);
const input = screen.getByPlaceholderText("Enter your email");
fireEvent.change(input, { target: { value: "test@mail.com" } });
```

### 5. Viết test cho component cần gì?
Dùng render() để render component.

Dùng screen.getByText(), getByRole() để truy cập phần tử.

Dùng fireEvent hoặc userEvent để mô phỏng hành vi.

Kiểm tra bằng expect(...).

### 6. Mock trong test là gì?
Là giả lập function/API/module để test logic mà không gọi thật.

Ví dụ: mock API bằng jest.fn() hoặc msw (Mock Service Worker).

```
const mockFetch = jest.fn(() => Promise.resolve({ json: () => data }));
```
### 7. Coverage là gì?
Là tỷ lệ code được kiểm thử bằng test.

Có thể đo bằng --coverage trong Jest.

npm test -- --coverage

### 8. E2E test là gì? Khi nào cần?
Mô phỏng hành vi người dùng thật trên browser.

Dùng để test flow thực tế: đăng nhập, thêm sản phẩm, đặt hàng.

Dùng Cypress, Playwright, TestCafe...

### 9. TDD là gì?
Test-Driven Development: viết test trước, sau đó viết code cho pass test.

Lợi ích: thiết kế tốt hơn, ít bug, logic rõ ràng.

### 10. Một số best practices khi viết test:
Test hành vi, không test chi tiết implementation.

Ưu tiên test các logic quan trọng.

Không test những thứ của thư viện (đã được test sẵn).

Đặt tên test rõ ràng, dễ hiểu.

Đảm bảo test chạy độc lập, không phụ thuộc lẫn nhau.

## 🔹 11. TESTING IN REACT

### 1. Why do we write tests?
- Ensure the app works as expected.
- Prevent bugs during refactoring.
- Increase confidence before deployment.
- Save time by automating manual checks.

---

### 2. Types of tests in frontend?
- **Unit Test**: Test small units (functions, components) in isolation.
- **Integration Test**: Test how multiple pieces work together.
- **E2E Test (End-to-End)**: Simulate real user behavior (clicks, typing, navigation).

---

### 3. Popular testing libraries for React?
- **Jest** – powerful test runner (unit + integration).
- **React Testing Library (RTL)** – test components from the user's perspective.
- **Cypress** – for E2E browser testing.
- **Vitest** – fast alternative to Jest for Vite-based projects.

---

### 4. What is React Testing Library (RTL)?
- RTL encourages testing UI like a real user interacts.
- Prefer selecting elements by **text**, **placeholder**, or **role**, not by class or ID.

```
render(<LoginForm />);
const input = screen.getByPlaceholderText("Enter your email");
fireEvent.change(input, { target: { value: "test@mail.com" } });
```

### 5. What do you need to test a React component?
Use render() to mount the component.

Use queries like getByText, getByRole to access elements.

Use fireEvent or userEvent to simulate actions.

Use expect(...) to assert the results.

### 6. What is mocking in tests?

Simulate external dependencies or functions.

Helps isolate logic without making real API calls or imports.

const mockFetch = jest.fn(() => Promise.resolve({ json: () => data }));

### 7. What is test coverage?
Measures how much of your code is tested.

You can view it with Jest's --coverage flag.

npm test -- --coverage

### 8. What is E2E testing? When is it needed?

Simulates real user flows in the browser (e.g. login, checkout).

Ensures the entire system works from frontend to backend.

Tools: Cypress, Playwright, TestCafe.

### 9. What is TDD?

Test-Driven Development: write tests before writing code.

Pros:

Forces clear design

Reduces bugs

Improves focus on expected behavior

### 10. Best practices when writing tests:
Test behavior, not implementation.

Focus on critical logic, not every tiny detail.

Don’t test third-party libraries (they’re already tested).

Write clear, descriptive test names.

Ensure tests are independent and isolated.