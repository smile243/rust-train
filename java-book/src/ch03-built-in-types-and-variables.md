# 3. 内置类型与变量

## 绑定、可变性与遮蔽

Java 的 `var` 让编译器推断局部变量类型。Rust 的 `let` 也支持类型推断，但默认不能重新赋值。需要修改某个绑定时，再加 `mut`。

```rust
fn main() {
    let status = "503";
    let status: u16 = status.parse().expect("known numeric literal");
    let mut failures = 0_u64;
    if status >= 500 {
        failures += 1;
    }
    assert_eq!(failures, 1);
}
```

第二个 `let status` 创建了新绑定，这叫**遮蔽（shadowing）**，因此类型可以改变。若直接向原字符串变量赋一个数字，即使加了 `mut` 也会报类型错误。这里用 `expect` 是因为我们确信字面量可以解析。面对用户输入，应当[返回错误](ch09-error-handling.md)。

Java 的 `final StringBuilder b` 禁止把 `b` 指向另一个对象，但仍能调用 `b.append(...)`。Rust 的 `String::push_str` 要求可变访问，仅有共享引用时不能调用。`Mutex` 等类型提供了通过共享引用修改内部数据的专门接口，因此绑定不可变不代表其能访问的一切都不可变。

## 根据取值范围选择数字类型

| Java | Rust | 注意事项 |
|---|---|---|
| `byte` | `i8` | Rust 通常用 `u8` 表示原始字节。 |
| `short`、`int`、`long` | `i16`、`i32`、`i64` | Rust 还提供 `u16` 等无符号整数。 |
| 数组下标 `int` | `usize` | 位宽取决于目标平台，不宜作为协议中的定长字段。 |
| `float`、`double` | `f32`、`f64` | 都无法保证十进制运算精确。 |
| `boolean` | `bool` | 两种语言的条件判断都需要布尔值。 |
| `char` | 没有完全对应的类型 | Java 的 `char` 是一个 UTF-16 码元，Rust 的 `char` 是一个 Unicode 标量值。 |

Java 在很多算术表达式中会自动提升较小的整数类型。Rust 通常要求显式转换，也允许你明确指定溢出策略，避免结果随构建配置改变。

```rust
fn main() {
    let count = 255_u8;
    assert_eq!(count.checked_add(1), None);
    assert_eq!(count.saturating_add(1), 255);
    assert_eq!(count.wrapping_add(1), 0);
    assert_eq!(u64::from(count) + 1, 256);
    assert!(u8::try_from(503).is_err());
}
```

`checked_add` 在溢出时返回 `None`，`saturating_add` 停在最大值，`wrapping_add` 则回绕到零。需要精确计数时，饱和运算会悄悄丢失信息。可以换更宽的类型，并决定如何报告溢出。`503_u16 as u8` 会截断高位，不会检查能否容纳 `503`。

## 一条路径，三种长度

```java
String route = "/猫𝄞";
System.out.println(route.length());                              // 4
System.out.println(route.codePointCount(0, route.length()));     // 3
System.out.println(route.getBytes(java.nio.charset.StandardCharsets.UTF_8).length); // 8
```

用 UTF-8 编码，斜杠占一个字节，“猫”占三个字节，末尾的音乐符号占四个字节。在 Java 中，这个音乐符号占两个 `char`。Rust 字符串保证是合法 UTF-8，`len()` 统计字节数，切片两端必须落在字符边界上。

```rust
fn main() {
    let route = String::from("/猫𝄞");
    assert_eq!(route.len(), 8);
    assert_eq!(route.chars().count(), 3);
    assert_eq!(route.encode_utf16().count(), 4);
    assert_eq!(route.get(1..4), Some("猫"));
    assert_eq!(route.get(1..2), None);
}
```

`route[1]` 无法编译。`&route[1..2]` 能编译，但结束位置切进了一个字符，运行时会触发 panic。拿不准边界时用 `get`。即使是 `.chars().count()`，统计的也不一定是肉眼看见的字符数：`e` 和一个组合重音符号就是两个标量值。

## `String` 持有文本，`&str` 借用文本

```rust
fn path_only(target: &str) -> &str {
    target.split_once('?').map_or(target, |(path, _)| path)
}

fn main() {
    let mut owned = String::from("/orders");
    owned.push_str("?page=2");
    assert_eq!(path_only(&owned), "/orders");
    assert_eq!(path_only("/health"), "/health");
}
```

`path_only` 没有创建新字符串。找到 `?` 时，`split_once` 返回原输入的两个切片；找不到时，`map_or` 返回原输入。参数写成 `&str`，就既能接收字面量，也能接收借用的 `String`。Rust 的字符串用 `==` 比较内容，Java 的字符串用 `==` 比较引用。

## 练习：安全截短路径

取路径的前两个 Unicode 标量值，返回一个独立拥有内容的预览字符串。如果输入只有 `/`，应该怎样处理？

<details>
<summary>参考答案</summary>

```rust
fn preview(route: &str) -> String {
    route.chars().take(2).collect()
}

fn main() {
    assert_eq!(preview("/猫𝄞"), "/猫");
    assert_eq!(preview("/"), "/");
}
```

输入耗尽时 `take` 会提前停止，`collect` 构造目标 `String`。这里限制的是标量值数量，不适用于只能容纳两个字节的协议字段。

</details>
