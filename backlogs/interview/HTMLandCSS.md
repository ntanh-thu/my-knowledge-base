## 🔹 2. HTML & CSS

### 1. Semantic HTML là gì?

- Semantic HTML là việc sử dụng các thẻ HTML thể hiện đúng ý nghĩa của nội dung, ví dụ: `<article>`, `<section>`, `<nav>`, `<header>`, `<footer>`.
- Giúp cải thiện khả năng truy cập (accessibility), SEO và khả năng đọc hiểu mã nguồn.

### 2. Flexbox và Grid – khi nào nên dùng?

- **Flexbox**: dùng để bố trí một chiều (theo hàng hoặc cột). Phù hợp để căn chỉnh các phần tử trong 1 dòng/1 cột.
- **Grid**: dùng để bố trí hai chiều (hàng và cột). Phù hợp với layout phức tạp toàn trang.
- Gợi ý: dùng **Flexbox** cho component nhỏ, **Grid** cho layout toàn trang.

### 3. Làm sao để responsive giao diện?

- Dùng đơn vị tương đối (`%`, `vw`, `em`, `rem`) thay vì `px` cố định.
- Sử dụng media queries để chia breakpoint cho từng kích thước màn hình.
- Áp dụng Flexbox hoặc Grid để bố trí linh hoạt.
- Tránh dùng width cố định; nên dùng `max-width`, `min-width`.

### 4. Làm sao để căn giữa một phần tử theo chiều dọc và ngang?

- **Dùng Flexbox**:

```css
display: flex;
justify-content: center;
align-items: center;
```

- **Dùng position absolute**:

```
position: absolute;
top: 50%;
left: 50%;
transform: translate(-50%, -50%);
```

### 5. Sự khác biệt giữa em, rem, %, vw, vh?

em: dựa vào font-size của phần tử cha.

rem: dựa vào font-size của thẻ html (gốc).

%: tỉ lệ phần trăm so với phần tử cha.

vw: 1% chiều rộng của viewport (cửa sổ trình duyệt).

vh: 1% chiều cao của viewport.

## 🔹 2. HTML & CSS - ENGLISH VERSION

### 1. What is Semantic HTML?

- Semantic HTML refers to using HTML tags that convey the meaning of the content (e.g., `<article>`, `<section>`, `<nav>`, `<header>`, `<footer>`).
- It improves accessibility, SEO, and code readability.

### 2. Flexbox vs Grid – when to use?

- **Flexbox**: one-dimensional layout (row or column). Best for aligning items in a single direction.
- **Grid**: two-dimensional layout (rows and columns). Best for building complex page layouts.
- Use **Flexbox** for components, **Grid** for overall layout.

### 3. How to make a layout responsive?

- Use relative units (`%`, `vw`, `em`, `rem`) instead of fixed `px`.
- Apply CSS media queries for breakpoints.
- Use Flexbox/Grid for fluid layouts.
- Avoid fixed widths and leverage max-width, min-width.

### 4. How to center an element both vertically and horizontally?

- **Using Flexbox**:

```css
  display: flex;
  justify-content: center;
  align-items: center;
```

- **Absolute positioning**:

```
position: absolute;
top: 50%;
left: 50%;
transform: translate(-50%, -50%);
```

### 5. Difference between em, rem, %, vw, vh?

em: relative to the font-size of the parent element.

rem: relative to the root font-size (usually html tag).

%: relative to the parent’s size (width or height).

vw (viewport width): 1% of the width of the browser viewport.

vh (viewport height): 1% of the height of the browser viewport.
