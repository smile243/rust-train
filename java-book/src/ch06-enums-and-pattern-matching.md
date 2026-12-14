# 6. 枚举与模式匹配

## 用一个枚举表达密封类型层次

我们想区分请求、注释和格式错误的行。如果用一个 Java 枚举存储所有可能的字段，还得规定哪些字段允许为 null。密封接口配合 record 可以直接表达这些情况：

```java
sealed interface Line permits Request, Comment, Invalid {}
record Request(int status, String route) implements Line {}
record Comment(String text) implements Line {}
record Invalid(int number, String reason) implements Line {}
```

Rust 的 `enum` 允许每个变体携带不同的数据。一个结构体同时包含**所有字段**，一个枚举值在某一时刻只属于**一个变体**。编译器会检查 `match` 是否覆盖了全部可能。

```rust
#[derive(Debug)]
enum Line {
    Request { status: u16, route: String },
    Comment(String),
    Invalid { number: usize, reason: String },
}

fn describe(line: &Line) -> String {
    match line {
        Line::Request { status: 500..=599, route } => format!("failure: {route}"),
        Line::Request { status, .. } => format!("ignored: {status}"),
        Line::Comment(text) => format!("comment: {text}"),
        Line::Invalid { number, reason } => format!("line {number}: {reason}"),
    }
}

fn main() {
    let lines = [
        Line::Request { status: 503, route: "/orders".into() },
        Line::Comment("deployment".into()),
        Line::Invalid { number: 3, reason: "missing route".into() },
    ];
    for line in &lines {
        println!("{}", describe(line));
    }
}
```

模式按顺序尝试。第一条分支只绑定 `route`，第二条用 `..` 忽略剩余字段。因为 `line` 是借来的，里面的字符串也以借用方式访问。`format!` 为返回结果创建新的 `String`。

试着给枚举添加 `Blank` 变体。编译器会指出 `describe` 漏掉了这种情况。如果提前用了通配符 `_`，就收不到提醒。只有确实打算统一处理剩余情况时，才使用通配符。

## 把缺失当作一种值

Java 的 `Optional<String>` 提醒调用者，方法可能没有文本可返回。Rust 的 `Option<T>` 有 `Some(T)` 和 `None` 两种变体，适用于整数、切片引用和拥有所有权的字符串。普通 `&str` 不可能为 null。

```rust
fn route_field(line: &str) -> Option<&str> {
    let (_, route) = line.split_once(' ')?;
    Some(route)
}

fn main() {
    assert_eq!(route_field("503"), None);
    assert_eq!(route_field("503 "), Some(""));
    assert_eq!(route_field("503 /orders"), Some("/orders"));
    let visible = route_field("503 ").filter(|s| !s.is_empty());
    assert_eq!(visible.unwrap_or("<missing>"), "<missing>");
}
```

`?` 从 `Some` 中取出值，遇到 `None` 则直接从 `route_field` 返回 `None`。这个函数只检查分隔符，不校验状态码和路径。为了显示，`filter` 有意合并了两种情况。[第 9 章](ch09-error-handling.md)的解析器会保留拒绝一行输入的具体原因。

| Java `Optional` | Rust `Option` | 行为 |
|---|---|---|
| `map` | `map` | 转换存在的值 |
| `flatMap` | `and_then` | 转换函数本身也可能不返回值 |
| `orElse` | `unwrap_or` | 即使有值也会先计算备用值 |
| `orElseGet` | `unwrap_or_else` | 只有需要时才计算备用值 |

## 查看内容而不消耗原值

```rust
fn main() {
    let route = Some(String::from("/orders"));
    if let Some(path) = route.as_deref() {
        assert!(path.starts_with('/'));
    }
    assert_eq!(route.map(|s| s.len()), Some(7));
}
```

`as_deref()` 把 `Option<String>` 转为 `Option<&str>` 供检查。后面的 `map` 接管原来的选项值。如果去掉 `as_deref`，并按值绑定里面的 `String`，后面再用原选项就无法编译。

## 练习：给路径字段分类

区分没有分隔符、路径为空、路径以 `/` 开头以及其他文本。试着在模式后面加一个 `if`，这种附加条件叫作匹配守卫。

<details>
<summary>参考答案</summary>

```rust
fn label(route: Option<&str>) -> &'static str {
    match route {
        None => "absent",
        Some("") => "empty",
        Some(path) if path.starts_with('/') => "path",
        Some(_) => "other",
    }
}

fn main() {
    assert_eq!(label(None), "absent");
    assert_eq!(label(Some("")), "empty");
    assert_eq!(label(Some("/")), "path");
    assert_eq!(label(Some("orders")), "other");
}
```

即使 `Some(path)` 匹配成功，守卫条件也可能为假，所以最后一条分支不能省略。

</details>
