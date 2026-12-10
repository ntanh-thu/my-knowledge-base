## 🔹 12. BẢO MẬT TRONG FRONTEND

### 1. Tại sao bảo mật frontend quan trọng?
- Dù frontend không trực tiếp xử lý logic quan trọng như backend, nhưng:
  - Là cổng vào chính của người dùng.
  - Dễ bị khai thác nếu thiếu bảo vệ (XSS, CSRF...).
  - Là nơi bảo vệ thông tin nhạy cảm như token, cookie, form...

---

### 2. Những lỗ hổng phổ biến trong frontend là gì?

#### a. **XSS (Cross-site Scripting)**
- Hacker chèn mã JavaScript độc hại vào trang web → đánh cắp dữ liệu, điều khiển người dùng.
- Thường xảy ra khi render nội dung không được escape.

#### b. **CSRF (Cross-site Request Forgery)**
- Hacker lợi dụng trình duyệt người dùng để gửi request trái phép tới backend.

#### c. **Token leakage**
- Token bị lưu sai chỗ (ví dụ: localStorage) hoặc bị lộ qua URL, console, log.

#### d. **Open Redirect**
- Hacker dụ người dùng truy cập URL giả mạo thông qua tham số `redirect`.

---

### 3. Cách bảo vệ chống XSS?
- Escape toàn bộ dữ liệu đầu vào người dùng.
- Tránh sử dụng `dangerouslySetInnerHTML` trừ khi thực sự cần thiết.
- Sử dụng các thư viện an toàn như DOMPurify khi cần render HTML.
- Thiết lập header `Content-Security-Policy`.

---

### 4. Cách bảo vệ chống CSRF?
- Backend nên yêu cầu CSRF Token.
- Sử dụng SameSite cookie (`SameSite=Lax` hoặc `Strict`) để ngăn cross-site request.
- Luôn xác thực danh tính người dùng (auth) khi thực hiện hành động quan trọng.

---

### 5. Bảo mật với token (JWT)?
- Không lưu token trong `localStorage` vì có thể bị XSS đánh cắp.
- Lưu token trong `httpOnly cookie` (không thể truy cập bằng JS).
- Thiết lập thời gian sống ngắn và refresh token thường xuyên.

---

### 6. Làm sao bảo vệ form & input người dùng?
- Sử dụng `input type="email"`, `type="number"`... phù hợp.
- Escape dữ liệu đầu ra.
- Tắt autocomplete nếu không cần (`autocomplete="off"`).
- Hạn chế thao tác copy/paste nếu là thông tin nhạy cảm.

---

### 7. Có nên ẩn logic bằng obfuscation?
- Không! Frontend code luôn bị “leak” (người dùng có thể xem bằng DevTools).
- Không nên đặt **secret key**, thông tin nhạy cảm vào frontend.
- Có thể dùng obfuscation (làm khó hiểu code) để tránh reverse, nhưng không thay thế bảo mật thực sự.

---

### 8. Cách kiểm tra bảo mật frontend?
- Dùng công cụ như:
  - **Lighthouse**: có kiểm tra bảo mật cơ bản.
  - **OWASP ZAP**: kiểm thử lỗ hổng tự động.
  - **Burp Suite**: giả lập tấn công HTTP.
- Code review & audit định kỳ.

---

### 9. Các best practices quan trọng
- Không log thông tin nhạy cảm ra console.
- Cẩn thận khi xử lý URL và redirect.
- Validate dữ liệu cả frontend và backend.
- Cập nhật thư viện phụ thuộc thường xuyên để tránh lỗ hổng.

## 🔹 12. SECURITY IN FRONTEND

### 1. Why is frontend security important?
- Frontend is the **entry point** for users and attackers.
- Security flaws here can lead to:
  - **Data leaks**
  - **Token theft**
  - **Malicious script injection**
  - **Unwanted access to backend APIs**

---

### 2. Common security vulnerabilities in frontend?

#### a. **XSS (Cross-Site Scripting)**
- Injecting malicious JavaScript into your site.
- Can steal cookies, tokens, or manipulate the DOM.

#### b. **CSRF (Cross-Site Request Forgery)**
- Tricking users into submitting unwanted requests while authenticated.

#### c. **Token Leakage**
- Tokens stored in `localStorage` or exposed in logs can be stolen.

#### d. **Open Redirect**
- Redirecting users to malicious sites using URL parameters.

---

### 3. How to protect against XSS?
- Always **sanitize user input** and output.
- Avoid `dangerouslySetInnerHTML` in React.
- Use libraries like **DOMPurify** to sanitize HTML safely.
- Set `Content-Security-Policy` headers to restrict scripts.

---

### 4. How to protect against CSRF?
- Use **CSRF tokens** on sensitive POST requests.
- Use **SameSite cookies** (`Lax` or `Strict`) to limit cross-site requests.
- Require authentication for all state-changing actions.

---

### 5. Best practices for token storage (e.g. JWT)?
- **Avoid localStorage** – it’s accessible via JavaScript (XSS risk).
- Prefer `httpOnly` cookies (inaccessible from JS).
- Use **short-lived access tokens** + refresh tokens with rotation.
- Secure cookies with `Secure`, `SameSite`, and `httpOnly` flags.

---

### 6. How to secure user forms?
- Use semantic `input` types like `email`, `password`, `number`.
- Escape user-generated output before rendering.
- Turn off autocomplete where necessary: `autocomplete="off"`.
- Disable paste/copy on sensitive inputs if needed.

---

### 7. Can frontend logic be hidden with obfuscation?
- No. **All frontend code can be viewed in DevTools**.
- Never include secrets, API keys, or sensitive logic in frontend code.
- Obfuscation only slows attackers down, it doesn’t secure the code.

---

### 8. How to audit frontend security?
- Use tools like:
  - **Lighthouse**: basic security audits.
  - **OWASP ZAP**: automated vulnerability scanning.
  - **Burp Suite**: simulate attacks and proxy requests.
- Perform regular **code reviews** and **dependency audits**.

---

### 9. Key security best practices
- Never log sensitive data to the console.
- Be cautious with redirects and dynamic URLs.
- Always validate data both **client-side and server-side**.
- Keep dependencies updated to avoid known vulnerabilities.

