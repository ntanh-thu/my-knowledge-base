## 🔹 1. CƠ BẢN VỀ JAVASCRIPT

### 1. Sự khác nhau giữa var, let, và const?
- `var`: có phạm vi function scope, bị hoisting, có thể khai báo lại và gán lại.
- `let`: block scope, bị hoisting nhưng không được sử dụng trước khi khai báo (TDZ), không thể khai báo lại trong cùng 1 block.
- `const`: giống `let` nhưng không thể gán lại giá trị sau khi khai báo.

### 2. Giải thích về hoisting trong JavaScript.
- Là cơ chế JavaScript đưa phần khai báo biến và hàm lên đầu phạm vi (scope) của nó.
- `var` và function sẽ được hoisted, nhưng `let` và `const` chỉ được hoisted tên chứ không khởi tạo (TDZ – Temporal Dead Zone).

### 3. 'this' trong JavaScript hoạt động như thế nào?
- `this` phụ thuộc vào cách hàm được gọi.
  - Trong hàm thông thường: `this` là `undefined` trong strict mode, hoặc là `window` trong non-strict.
  - Trong method của object: `this` là object đó.
  - Trong arrow function: `this` là của lexical scope (ngữ cảnh nơi function được tạo ra).

### 4. Closure là gì? Ứng dụng thực tế?
- Closure là một hàm ghi nhớ phạm vi biến nơi nó được tạo ra, ngay cả khi hàm đó được thực thi bên ngoài phạm vi đó.
- Ứng dụng: giữ trạng thái, tạo function riêng biệt, mô phỏng private variables.

### 5. Event loop là gì? Call stack và task queue?
- Event loop điều phối việc thực thi các tác vụ không đồng bộ.
- Call stack chứa các lời gọi hàm đang thực thi.
- Task queue (hoặc callback queue) chứa các callback chờ được xử lý sau khi call stack trống.

### 6. Promise và async/await khác nhau như thế nào?
- `Promise` là đối tượng đại diện cho một hành động bất đồng bộ.
- `async/await` là cú pháp giúp viết code bất đồng bộ dễ đọc hơn, dựa trên `Promise`.

### 7. Debounce và throttle là gì? Khi nào nên dùng?
- **Debounce**: chỉ chạy hàm sau một khoảng thời gian không có event nào xảy ra. Dùng cho search, resize, input.
- **Throttle**: giới hạn số lần thực thi hàm trong khoảng thời gian nhất định. Dùng cho scroll, resize, drag.


## 🔹 1. JAVASCRIPT BASICS - ENGLISH VERSION

### 1. Difference between `var`, `let`, and `const`?
- `var`: function-scoped, hoisted, can be re-declared and reassigned.
- `let`: block-scoped, hoisted but in Temporal Dead Zone (TDZ), cannot be re-declared in the same block.
- `const`: like `let` but cannot be reassigned after declaration.

### 2. What is hoisting in JavaScript?
- Hoisting is JavaScript’s default behavior of moving declarations to the top of their scope.
- `var` and function declarations are hoisted.
- `let` and `const` are hoisted too, but are not initialized (they remain in the TDZ).

### 3. How does `this` work in JavaScript?
- Depends on how a function is called:
  - Regular function: `this` is `undefined` in strict mode, or `window` in non-strict mode.
  - Object method: `this` refers to the object.
  - Arrow function: `this` is lexically scoped (inherits from the parent scope).

### 4. What is a closure? Real-world use cases?
- A closure is a function that retains access to its lexical scope even when executed outside that scope.
- Use cases: maintaining state, creating private variables, function factories.

### 5. What is the event loop? Call stack and task queue?
- The event loop manages asynchronous operations in JavaScript.
- **Call stack**: holds the currently executing functions.
- **Task queue**: stores callback functions waiting to be executed once the call stack is empty.

### 6. Difference between Promise and async/await?
- A `Promise` represents a value that may be available now, later, or never.
- `async/await` is syntactic sugar on top of Promises, allowing cleaner, synchronous-looking asynchronous code.

### 7. What are debounce and throttle? When to use?
- **Debounce**: delays function execution until after a specified period of inactivity. Useful for search input, resize.
- **Throttle**: limits the function execution to once per interval. Useful for scroll, drag events.
