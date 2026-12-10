🧭 FRONTEND FOUNDATION ROADMAP (DETAILED)
1️⃣ Browser Fundamentals

Hiểu trình duyệt hoạt động

1.1 Browser rendering pipeline

Bạn cần học:

- HTML parsing → DOM
- CSS parsing → CSSOM
- Render tree
- Layout (reflow)
- Paint
- Composite

1.2 Critical rendering path

- CSS blocking render
- JS blocking render
- `<script async>`
- `<script defer>`
- preload
- prefetch

1.3 Reflow vs Repaint

Bạn cần hiểu:

- reflow là gì
- repaint là gì
- cái nào tốn performance hơn
- thuộc tính CSS gây reflow
- tránh layout thrashing

2️⃣ DOM

2.1 DOM structure
- DOM tree
- Node vs Element
- parentNode
- childNodes
- siblings

2.2 DOM query
- document.getElementById
- document.querySelector
- document.querySelectorAll

2.3 DOM manipulation
- innerHTML
- textContent
- appendChild
- removeChild
- classList
- style

2.4 Event system

Bạn cần học:

- addEventListener
- event bubbling
- event capturing
- stopPropagation
- preventDefault
- event delegation

3️⃣ Event Loop

3.1 Call stack
- synchronous execution
- stack frame

3.2 Web APIs
- setTimeout
- setInterval
- fetch
- DOM events

3.3 Task queues
- callback queue
- microtask queue

3.4 Microtask vs Macrotask

Microtask:

- Promise
- queueMicrotask

Macrotask:

- setTimeout
- setInterval

4️⃣ JavaScript Runtime

4.1 Execution context
- global context
- function context
- block scope

4.2 Scope
- global scope
- function scope
- block scope

4.3 Closure
- lexical scope
- closure memory

4.4 this
- arrow function
- normal function
- bind
- call
- apply

5️⃣ Web APIs / Storage

5.1 localStorage
- setItem
- getItem
- removeItem
- JSON stringify

5.2 sessionStorage
- session lifecycle
- tab scope

5.3 Cookie
- cookie vs localStorage
- httpOnly cookie
- secure cookie
- sameSite

6️⃣ HTTP / Network

6.1 HTTP methods
- GET
- POST
- PUT
- PATCH
- DELETE

6.2 Status code
- 200 OK
- 201 Created
- 204 No content
- 400 Bad request
- 401 Unauthorized
- 403 Forbidden
- 404 Not found
- 500 Server error

6.3 Request
- headers
- body
- query params
- path params

6.4 Response
- response body
- headers
- status

7️⃣ Rendering Types

7.1 CSR
- client render
- SPA

7.2 SSR
- server render
- hydration

7.3 SSG
- static build

7.4 ISR
- incremental static regenerate

8️⃣ Performance

8.1 Debounce
- search input
- API call

8.2 Throttle
- scroll event
- resize

8.3 Lazy loading
- React.lazy
- dynamic import

8.4 Code splitting
- chunk
- bundle

8.5 Memoization
- useMemo
- useCallback