Củng hóa HTML/CSS/JS Cơ bản + Giới thiệu bản thân

| Ngày | FE                        | English                   |
| ---- | ------------------------- | ------------------------- |
| T2   | `map`, `filter`, `reduce` | 5 câu giới thiệu + ghi âm |

## Front-end

🔷 map()

- map() là gì? Khi nào sử dụng?

map() là một phương thức của Array trong JavaScript giúp tạo ra một mảng mới bằng cách áp dụng một hàm xử lý lên từng phần tử của mảng gốc. Tôi sử dụng map() khi cần biến đổi dữ liệu từ mảng này sang mảng khác, ví dụ như chuyển đổi định dạng dữ liệu hoặc render danh sách component trong ReactJS.

- Sự khác biệt giữa map() và forEach() là gì?

map() luôn trả về một mảng mới chứa kết quả của callback.

forEach() không trả về mảng mới, chỉ thực hiện hành động với từng phần tử.
Trong React, tôi dùng map() để render danh sách, còn forEach() chỉ dùng khi tôi không cần lấy kết quả trả về.

- Tại sao nên dùng map() trong React?

Trong React, khi tôi cần render một danh sách các phần tử JSX, tôi dùng map() vì nó giúp tạo ra một mảng mới các phần tử React một cách ngắn gọn, dễ đọc và dễ bảo trì.

- Ví dụ cơ bản về map():

const numbers = [1, 2, 3];
const doubled = numbers.map(num => num \* 2); // [2, 4, 6]
Hoặc render trong React:

`{numbers.map(num => <li key={num}>{num}</li>)}`

- Điều gì xảy ra nếu quên return trong map()?

Nếu quên return, map() sẽ trả về undefined cho từng phần tử, dẫn đến mảng kết quả là [undefined, undefined, undefined].

---

🔷 filter()

- filter() khác gì map()?

filter() dùng để lọc các phần tử trong mảng dựa trên điều kiện boolean trả về từ callback. Nó chỉ giữ lại các phần tử trả về true.
map() thì luôn biến đổi từng phần tử sang giá trị khác, còn filter() giữ hoặc loại bỏ phần tử.

- Cách lọc số chẵn trong mảng [1, 2, 3, 4, 5]:

`const evenNumbers = [1, 2, 3, 4, 5].filter(num => num % 2 === 0);
// Kết quả: [2, 4]`

- filter() có thay đổi mảng gốc không?

Không. filter() luôn trả về một mảng mới, không làm thay đổi mảng gốc, giúp code an toàn và dễ bảo trì.

- Có thể kết hợp map() và filter() không?
  Có, rất phổ biến. Ví dụ:

`const numbers = [1, 2, 3, 4, 5];
const doubledEvens = numbers
  .filter(num => num % 2 === 0)
  .map(num => num * 2); // [4, 8]`

Tôi dùng cách này nhiều khi render dữ liệu đã được xử lý trước trong React.

- Khi nào nên dùng filter() trong React?

Tôi dùng filter() để lọc dữ liệu trước khi render, ví dụ lọc sản phẩm còn hàng hoặc người dùng đang hoạt động (active).

---

🔷 reduce()

- reduce() là gì?

reduce() giúp “rút gọn” một mảng thành một giá trị duy nhất, có thể là số, chuỗi, object hoặc mảng. Tôi dùng reduce() khi cần tính toán tổng, gom nhóm hoặc chuyển đổi dữ liệu phức tạp.

- Ví dụ tính tổng số:

`const numbers = [1, 2, 3, 4];
const total = numbers.reduce((sum, num) => sum + num, 0); // 10`

- Có thể dùng reduce() tạo object không? Ví dụ:

`const users = ["alice", "bob", "alice"];
const count = users.reduce((acc, user) => {
    acc[user] = (acc[user] || 0) + 1;
    return acc;
    },
{});
// Kết quả: { alice: 2, bob: 1 }`

- Khi nào nên dùng reduce() thay vì map() và filter()?

Tôi dùng reduce() khi cần tổng hợp thành một giá trị duy nhất. Ví dụ tính tổng giá sản phẩm trong giỏ hàng:

`const cart = [{ price: 100 }, { price: 200 }];
const total = cart.reduce((sum, item) => sum + item.price, 0); // 300`

Nếu tôi chỉ cần lọc hoặc biến đổi thì dùng filter() hoặc map() sẽ đơn giản hơn.

- Lợi ích của reduce() là gì?

Giúp tôi viết code ngắn gọn, gộp nhiều thao tác thành một vòng lặp duy nhất, tối ưu performance khi xử lý dữ liệu lớn.


# ✅ Interview Q&A Summary – `map()`, `filter()`, `reduce()`

| **Question** | **Answer (Sample)** |
|---------------|----------------------|
| **What is `map()` and when do you use it?** | `map()` is an Array method in JavaScript that creates a new array by transforming each element of the original array using a callback function. I use `map()` when I want to transform data or render lists in React. |
| **Difference between `map()` and `forEach()`?** | `map()` returns a new array, `forEach()` does not return anything. I use `map()` when I need a new transformed array, and `forEach()` for side effects like logging. |
| **Why do you often use `map()` in React?** | Because in React we often need to render lists of components, and `map()` conveniently returns an array of JSX elements. |
| **Example of `map()` usage?** | `[1, 2, 3].map(num => num * 2)` returns `[2, 4, 6]`. |
| **What happens if you forget `return` inside `map()`?** | The new array will contain `undefined` for each element because nothing is returned in the callback function. |
| **How is `filter()` different from `map()`?** | `filter()` returns a new array with elements that pass a condition (true/false), while `map()` transforms every element and returns a new array of the same length. |
| **How to filter even numbers from `[1, 2, 3, 4, 5]`?** | `[1, 2, 3, 4, 5].filter(num => num % 2 === 0)` returns `[2, 4]`. |
| **Does `filter()` modify the original array?** | No, it returns a new array and leaves the original array unchanged. |
| **Can you combine `map()` and `filter()`?** | Yes. Example: `[1, 2, 3, 4].filter(n => n % 2 === 0).map(n => n * 2)` returns `[4, 8]`. |
| **When do you use `filter()` in React?** | When I need to filter out certain data before rendering, like showing only active users or in-stock products. |
| **What is `reduce()` and when do you use it?** | `reduce()` processes an array and returns a single value. I use it to calculate totals, counts, or group data. |
| **How do you sum numbers using `reduce()`?** | `[1, 2, 3].reduce((sum, num) => sum + num, 0)` returns `6`. |
| **Can you use `reduce()` to create an object?** | Yes. Example: `["a", "b", "a"].reduce((acc, v) => { acc[v] = (acc[v] || 0) + 1; return acc; }, {})` returns `{ a: 2, b: 1 }`. |
| **When do you use `reduce()` over `map()` and `filter()`?** | When I need to combine array values into a single result like sum, object mapping, or counting occurrences. |
| **What is the advantage of `reduce()`?** | It reduces multiple loops into one, making code cleaner and more efficient for aggregate calculations. |

## English

