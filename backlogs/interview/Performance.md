## 🔹 10. TỐI ƯU HIỆU NĂNG (PERFORMANCE) TRONG FRONTEND

### 1. Tại sao hiệu năng quan trọng?

- Trải nghiệm người dùng tốt hơn (UX).
- Giảm tỷ lệ thoát trang (bounce rate).
- SEO tốt hơn (Google đánh giá dựa trên hiệu suất).
- Tăng chuyển đổi (conversion rate).

---

### 2. Các chỉ số đánh giá hiệu năng phổ biến?

- **LCP (Largest Contentful Paint)**: thời gian hiển thị phần lớn nội dung.
- **FID (First Input Delay)**: độ trễ từ lần tương tác đầu tiên.
- **CLS (Cumulative Layout Shift)**: độ "xê dịch" layout gây khó chịu.
- **TTFB (Time to First Byte)**: thời gian nhận byte đầu tiên từ server.

---

### 3. Những nguyên nhân phổ biến gây chậm trang?

- Bundle JavaScript quá lớn.
- Hình ảnh chưa được nén.
- Render-blocking scripts.
- Quá nhiều re-render trong React.
- Quá nhiều HTTP request.

---

### 4. Cách tối ưu React app?

#### a. Code-splitting:

- Tách code bằng `React.lazy()` và `Suspense`.

```
const LazyComponent = React.lazy(() => import('./LazyComponent'));
```

#### b. Memo hóa:

Dùng React.memo, useMemo, useCallback để tránh render lại không cần thiết.

#### c. Pagination, Infinite Scroll:

Tránh load quá nhiều item/lần.

#### d. Debounce input:

Giảm số lần gọi API khi người dùng nhập.

### 5. Tối ưu hình ảnh như thế nào?

Dùng định dạng mới như WebP, AVIF.

Nén ảnh bằng TinyPNG, Squoosh.

Dùng srcSet và loading="lazy":

```
<img src="small.jpg" srcset="large.jpg 1024w" loading="lazy" />
```

### 6. Lazy load là gì?
   Chỉ tải phần nội dung khi cần (khi người dùng cuộn tới hoặc tương tác).

Áp dụng cho:

Ảnh

Component React (React.lazy)

Route (code-splitting)

### 7. Tools kiểm tra hiệu năng?
   Lighthouse (trong Chrome DevTools)

WebPageTest

PageSpeed Insights

React DevTools → highlight re-renders

### 8. Tối ưu build bằng Webpack/Vite thế nào?
   Tree-shaking (loại bỏ code không dùng).

Minify (terser, esbuild, vite).

Split bundle (splitChunks, dynamic import).

Giảm polyfill không cần thiết.

### 9. SSR và CSR ảnh hưởng hiệu năng ra sao?
Phương pháp Ưu điểm Nhược điểm  
SSR (Server-side Rendering) SEO tốt, TTFB thấp Server load cao  
CSR (Client-side Rendering) UX mượt sau lần đầu TTFB cao, SEO kém hơn  
SSG (Static Site Generation) Nhanh, hiệu quả Khó cập nhật real-time

### 10. Best practices tổng hợp:
    Load ít JS nhất có thể.

Ưu tiên dữ liệu quan trọng hiển thị trước.

Sử dụng CDN cho static files.

Tối ưu font (font-display: swap).

Sử dụng lazy load và prefetch khi cần.


## 🔹 10. PERFORMANCE OPTIMIZATION IN FRONTEND

### 1. Why is performance important?
- Better **user experience** (UX).
- Lower **bounce rates**.
- Better **SEO ranking** (Google uses performance metrics).
- Higher **conversion rates**.

---

### 2. Key performance metrics to track?
- **LCP (Largest Contentful Paint)**: Time to show the main content.
- **FID (First Input Delay)**: Delay between first interaction and response.
- **CLS (Cumulative Layout Shift)**: Layout instability/jumps.
- **TTFB (Time to First Byte)**: Time server takes to send the first byte.

---

### 3. Common causes of slow frontend apps?
- Large JavaScript bundles.
- Unoptimized images.
- Render-blocking scripts (e.g., CSS, fonts).
- Too many re-renders in React.
- Too many HTTP requests or heavy third-party scripts.

---

### 4. How to optimize a React app?

#### a. Code-splitting
Use `React.lazy()` and `Suspense` to lazy load components:

```
const LazyComponent = React.lazy(() => import('./LazyComponent'));
```

#### b. Memoization
Use React.memo, useMemo, useCallback to prevent unnecessary renders.

#### c. Pagination / Infinite Scroll
Avoid rendering too much data at once.

#### d. Debounce input
Throttle API calls when user is typing.

### 5. How to optimize images?
Use next-gen formats like WebP, AVIF.

Compress with tools like TinyPNG, Squoosh.

Use srcSet and loading="lazy":

```
<img src="small.jpg" srcset="large.jpg 1024w" loading="lazy" />
```

### 6. What is Lazy Loading?
Load content only when needed (e.g., on scroll or user action).

Use lazy loading for:

Images

React Components (React.lazy)

Routes (with dynamic imports)

### 7. Tools to audit performance?
Lighthouse (in Chrome DevTools)

PageSpeed Insights

WebPageTest

React DevTools (highlight unnecessary re-renders)

### 8. Webpack/Vite build optimization tips?
Tree-shaking: Remove unused code.

Minify JavaScript (Terser, esbuild).

Code-splitting: use splitChunks, dynamic imports.

Remove unused polyfills or third-party code.

### 9. How do SSR and CSR impact performance?
Rendering Method	Pros	Cons
SSR (Server-Side Rendering)	SEO-friendly, fast TTFB	Higher server load
CSR (Client-Side Rendering)	Smooth UX after initial load	Slow first render, SEO harder
SSG (Static Site Generation)	Very fast, pre-rendered	Harder to handle real-time content

### 10. Best Practices Summary:
Minimize JavaScript payloads.

Prioritize above-the-fold content.

Use CDN for static assets.

Optimize fonts (font-display: swap).

Lazy load and prefetch where possible.