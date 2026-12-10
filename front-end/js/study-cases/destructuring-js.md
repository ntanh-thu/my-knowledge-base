const { MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS } = ({} = { ...Product }); syntax này là gì
Đây là một kiểu destructuring + gán mặc định hơi “hack não” trong JavaScript 😄

Code của bạn:

const { MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS } = ({} = { ...Product });

Thực chất nó gồm 3 phần:

1. Spread object
   { ...Product }

Tạo một object mới copy toàn bộ property từ Product.

Ví dụ:

const Product = {
MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS: ['a', 'b'],
name: 'mouse'
};

thì:

{ ...Product }

sẽ thành:

{
MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS: ['a', 'b'],
name: 'mouse'
}

2. Assignment expression
   ({} = { ...Product })

Đây là phép gán.

Nó đang gán object bên phải vào {} bên trái.

Thực ra việc này gần như vô nghĩa 😅 vì {} không giữ giá trị nào cả.

Nhưng trong JavaScript:

(a = value)

sẽ trả về chính value.

Nên:

({} = { ...Product })

=> kết quả cuối cùng vẫn là object { ...Product }.

3. Object destructuring
   const { MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS } = ...

Lấy property MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS ra từ object.

Tương đương:

const MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS =
Product.MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS;

Viết đơn giản lại
Đoạn này:

const { MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS } = ({} = { ...Product });

gần như tương đương:

const { MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS } = Product;

hoặc:

const MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS =
Product.MOUSE_FUNC_REQUIRED_SYNAPSE_KEYS;

Tại sao người ta viết kiểu này?
Thường là:

code build/transpile từ Babel/TypeScript
minified code
hoặc ai đó cố “clone object trước khi destructure”
Nhưng trong trường hợp này:

({} = { ...Product })

không đem lại nhiều lợi ích thực tế.

Nó chỉ làm code khó đọc hơn thôi 😅
