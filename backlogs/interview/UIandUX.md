## 🔹 9. UI/UX TRONG FRONTEND (TIẾNG VIỆT)

### 1. Sự khác biệt giữa UI và UX là gì?
- **UI (User Interface)**: Giao diện người dùng — màu sắc, font chữ, layout, icon, animation...
- **UX (User Experience)**: Trải nghiệm người dùng — cảm giác khi dùng app, flow hợp lý, dễ hiểu, tiện lợi.

> 🧠 Ví dụ: Một nút đẹp là UI tốt. Nhưng nếu nút đó khó tìm hoặc gây nhầm lẫn thì UX tệ.

---

### 2. Nguyên tắc thiết kế UI/UX tốt?
- **K.I.S.S.** – Keep It Simple, Stupid.
- **Consistency** – nhất quán về màu, font, spacing.
- **Accessibility (a11y)** – hỗ trợ người khuyết tật (nên dùng `alt`, `aria`, contrast tốt).
- **Feedback rõ ràng** – loading, lỗi, success đều phải có thông báo.
- **Mobile-first** – ưu tiên thiết kế cho thiết bị di động trước.

---

### 3. Component Reusability là gì?
- Là khả năng **tái sử dụng** component cho nhiều phần khác nhau.
- Giúp code dễ bảo trì, giảm duplication, tăng hiệu suất teamwork.

> 📦 Ví dụ: Button, Modal, Dropdown, Toast, Form Field...

---

### 4. Các thư viện UI phổ biến cho React?
- **MUI (Material UI)**
- **Ant Design**
- **Chakra UI**
- **Tailwind CSS (utility-first CSS framework)**
- **ShadCN UI** – đang rất phổ biến hiện nay, kết hợp tốt với Tailwind + Radix UI.

---

### 5. Khi nào nên dùng custom component thay vì dùng UI library?
- Khi cần thiết kế đặc biệt, độc quyền, không theo tiêu chuẩn phổ biến.
- Khi UI library quá nặng hoặc không đáp ứng nhu cầu cụ thể.
- Khi cần kiểm soát tối đa về accessibility, performance.

---

### 6. Responsive Design là gì? Làm thế nào để làm được?
- Thiết kế **phản hồi theo kích thước màn hình** (desktop, tablet, mobile...).
- Dùng:
  - CSS media queries
  - Grid/Flexbox
  - Tailwind CSS với breakpoint (`sm:`, `md:`, `lg:`, `xl:`...)

---

### 7. Các yếu tố UX thường bị bỏ qua?
- Loading state rõ ràng.
- Empty state cho danh sách trống.
- Error state dễ hiểu, có hướng dẫn sửa.
- Skeleton UI (tải nhanh mà không gây giật).
- Animation hợp lý, không quá lạm dụng.

---

### 8. Micro-interactions là gì?
- Những chuyển động/feedback nhỏ giúp người dùng hiểu app đang hoạt động thế nào.
- Ví dụ: hover, transition, shake khi nhập sai, ripple effect...

---

### 9. Làm sao để cải thiện trải nghiệm người dùng?
- **Lắng nghe phản hồi thật sự từ người dùng.**
- Sử dụng công cụ như:
  - Google Analytics, Hotjar, Session Replay
- Test usability thường xuyên.

---

### 10. Những công cụ thiết kế mà frontend cần biết?
- **Figma** (phổ biến nhất)
- **Adobe XD**
- **Sketch**
- Ngoài ra cần quen thuộc với:
  - Design tokens
  - Dev Mode (xuất CSS từ Figma)
  - Handoff giữa design và dev

## 🔹 9. UI/UX IN FRONTEND (ENGLISH)

### 1. What is the difference between UI and UX?
- **UI (User Interface)**: The visual part – colors, fonts, layout, icons, animations...
- **UX (User Experience)**: How users feel using the app – clarity, flow, efficiency.

> 🧠 Example: A beautiful button is good UI. But if it's hard to find or confusing, it's bad UX.

---

### 2. Principles of good UI/UX design?
- **K.I.S.S.** – Keep It Simple, Stupid.
- **Consistency** – uniform styles (colors, fonts, spacing).
- **Accessibility (a11y)** – support screen readers, color contrast, `alt`, `aria-*` attributes.
- **Clear feedback** – loading, error, success messages should be obvious.
- **Mobile-first** – design for mobile before desktop.

---

### 3. What is Component Reusability?
- The ability to **reuse components** across different parts of the app.
- Helps with maintenance, reduces code duplication, improves scalability.

> 📦 Example: Buttons, Modals, Dropdowns, Toasts, Form Inputs...

---

### 4. Popular UI libraries for React?
- **MUI (Material UI)**
- **Ant Design**
- **Chakra UI**
- **Tailwind CSS** (utility-first CSS framework)
- **ShadCN UI** – trending now, combines well with Tailwind and Radix UI.

---

### 5. When should you build custom components instead of using a UI library?
- When you need **custom design** that libraries don’t support.
- When libraries are too heavy or restrictive.
- When you need full control over **accessibility** or **performance**.

---

### 6. What is Responsive Design and how do you implement it?
- Design that **adapts to screen size** (mobile, tablet, desktop).
- Use:
  - CSS Media Queries
  - Flexbox/Grid
  - Tailwind breakpoints (`sm:`, `md:`, `lg:`, `xl:`)

---

### 7. Commonly ignored UX details?
- Clear **loading states**.
- Thoughtful **empty states**.
- Friendly **error messages** with guidance.
- **Skeleton UI** for perceived performance.
- Subtle, useful **animations** (not overused).

---

### 8. What are Micro-interactions?
- Small visual/audio feedback that guide users through actions.
- Examples: hover effects, shaking on form error, button ripple.

---

### 9. How to improve UX effectively?
- **Collect real user feedback**.
- Use tools like:
  - Google Analytics
  - Hotjar
  - Session Replay tools
- Conduct usability testing often.

---

### 10. Design tools every frontend dev should know?
- **Figma** (most popular)
- **Adobe XD**
- **Sketch**
- Should also be familiar with:
  - Design tokens
  - Dev Mode (exporting styles/code from design tools)
  - Handoff process between design & dev teams

