## 🔹 8. TYPESCRIPT VỚI REACT

### 1. Tại sao nên dùng TypeScript với React?

- Phát hiện lỗi khi biên dịch, không phải khi runtime.
- Tăng tính rõ ràng và an toàn cho props, state, API.
- Cải thiện trải nghiệm khi viết code (IntelliSense, auto-complete).

### 2. Cách định nghĩa props trong component?

```
type GreetingProps = {
  name: string;
  age?: number;
};

const Greeting = ({ name, age }: GreetingProps) => (
  <p>Xin chào {name} - Tuổi: {age}</p>
);
```

### 3. Dùng TypeScript với useState như thế nào?

```
const [count, setCount] = useState<number>(0);
const [user, setUser] = useState<User | null>(null);
```

### 4. Cách định nghĩa type cho event trong form?

```
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
console.log(e.target.value);
}
```

### 5. Sự khác biệt giữa type và interface là gì?

interface có thể mở rộng và merge được.

type linh hoạt hơn, dùng được với union, tuple,...

Dùng cái nào cũng được cho props.

### 6. Khi nào cần dùng Generics trong React?

```
type ListProps<T> = {
items: T[];
renderItem: (item: T) => JSX.Element;
};

function List<T>({ items, renderItem }: ListProps<T>) {
return <ul>{items.map(renderItem)}</ul>;
}
```

### 7. Cách định kiểu cho forwardRef?

```
const Input = forwardRef<HTMLInputElement, InputProps>(
({ label }, ref) => (
<label>
{label}
<input ref={ref} />
</label>
)
);
```

### 8. Các lỗi phổ biến khi dùng TS với React?

Quên định kiểu rõ ràng.

Lạm dụng any.

Không xử lý null/undefined đúng cách.

---

### 📄 **[Section 8 - English Markdown Version]**

## 🔹 8. TYPESCRIPT WITH REACT

### 1. Why use TypeScript with React?

- Detects compile-time errors.
- Adds type safety for props, state, APIs.
- Better developer experience (IntelliSense, auto-complete).

### 2. How to define props in a component?

```type GreetingProps = {
  name: string;
  age?: number;
};

const Greeting = ({ name, age }: GreetingProps) => (
  <p>Hello {name} - Age: {age}</p>
)
```

### 3. How to use TypeScript with useState?

```
   const [count, setCount] = useState<number>(0);
   const [user, setUser] = useState<User | null>(null);
```

### 4. How to type form events?

```
   const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
   console.log(e.target.value);
   };
```

### 5. Difference between type and interface?

interface: extendable and mergeable.

type: more flexible (e.g. unions, tuples).

Both can be used for props.

### 6. When to use Generics in React?

```
type ListProps<T> = {
  items: T[];
  renderItem: (item: T) => JSX.Element;
};

function List<T>({ items, renderItem }: ListProps<T>) {
  return <ul>{items.map(renderItem)}</ul>;
}
```

### 7. How to type forwardRef components?

```
const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ label }, ref) => (
    <label>
      {label}
      <input ref={ref} />
    </label>
  )
);
```

### 8. Common mistakes using TS with React?

Missing type declarations.

Overusing any.

Not handling null/undefined properly.
