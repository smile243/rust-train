# 12. 闭包与迭代器

## 从 Stream 到迭代器，先看元素归谁

```java
var codes = java.util.List.of(200, 503, 404, 500, 503);
var labels = codes.stream()
    .filter(n -> n >= 500 && n <= 599)
    .map(n -> "HTTP " + n)
    .toList();
```

```rust
fn main() {
    let codes = vec![200_u16, 503, 404, 500, 503];
    let labels: Vec<String> = codes.iter()
        .copied()
        .filter(|n| (500..=599).contains(n))
        .map(|n| format!("HTTP {n}"))
        .collect();
    assert_eq!(labels, ["HTTP 503", "HTTP 500", "HTTP 503"]);
    assert_eq!(codes.len(), 5);
}
```

两条处理链都是惰性的，有消费者索取结果时才开始处理。`iter()` 产出引用，`copied()` 将每个 `&u16` 复制成 `u16`。`filter` 借用每一项来判断是否保留，`map` 则接收元素本身。最后 `collect` 根据目标类型构造结果。Java 的 `Stream.toList()` 返回不可修改的列表；Rust 的 `Vec` 可以通过可变绑定修改。

| 从 `Vec<T>` 开始 | 元素类型 | 对原向量的影响 |
|---|---|---|
| `v.iter()` 或 `for x in &v` | `&T` | 共享借用 |
| `v.iter_mut()` 或 `for x in &mut v` | `&mut T` | 独占借用，可就地修改元素 |
| `v.into_iter()` 或 `for x in v` | `T` | 移动向量，逐个交出元素所有权 |

```rust
fn main() {
    let mut routes = vec![String::from("/A"), String::from("/B")];
    for route in &mut routes {
        route.make_ascii_lowercase();
    }
    let selected: Vec<_> = routes.into_iter().filter(|s| s != "/b").collect();
    assert_eq!(selected, ["/a"]);
}
```

这个例子假设路径名不区分大小写。真实服务中，应先确认路由规则再决定是否统一大小写。把符合条件的字符串移入结果，就不用克隆内容。

## 闭包可以借用局部状态

Java 的 Lambda 捕获局部变量时，变量必须是 `final` 或事实上没有再被赋值。Rust 闭包可以可变借用局部变量，前提是借用期间没有其他与之冲突的访问。

```rust
fn main() {
    let mut inspected = 0;
    let first = [200, 503, 504].into_iter()
        .inspect(|_| inspected += 1)
        .find(|n| (500..=599).contains(n));
    assert_eq!(first, Some(503));
    assert_eq!(inspected, 2);
}
```

`find` 找到目标就停止。如果在 `inspect` 里做必须覆盖所有记录的统计，就会漏掉第三项。需要统计每一行时，务必遍历完整输入。

闭包 trait 描述的是**怎样调用**闭包：

- `Fn` 可以通过共享引用调用。
- `FnMut` 可能需要可变访问捕获的状态，如上面的计数器。
- `FnOnce` 可能消耗捕获的值，调用者只能保证能调用一次。

`move` 描述的是**怎样捕获**值，并不意味着闭包只能调用一次。

```rust
fn main() {
    let prefix = String::from("/api/");
    let matches = move |path: &str| path.starts_with(&prefix);
    assert!(matches("/api/orders"));
    assert!(!matches("/health"));
}
```

## 收集值，也可以收集结果

```rust
fn main() {
    let raw = ["200", "bad", "503"];
    let strict: Result<Vec<u16>, _> = raw.iter().map(|s| s.parse()).collect();
    let lenient: Vec<u16> = raw.iter().filter_map(|s| s.parse().ok()).collect();
    assert!(strict.is_err());
    assert_eq!(lenient, [200, 503]);
}
```

把结果收集到 `Result` 中，遇到第一个错误就会停止。`filter_map` 配合 `ok()` 则会丢弃错误，继续处理后续输入。两者都没有记录坏数据的行号。如果既要有效数据又要错误明细，用普通的 `for` 循环配合 `match` 往往更清楚。

## 练习：只取走表头

给定文本 `"status route\n503 /a\n500 /b"` 的行迭代器，先单独收集第一行，再用同一个迭代器统计剩余行数。`by_ref` 在这里起什么作用？

<details>
<summary>参考答案</summary>

```rust
fn main() {
    let mut lines = "status route\n503 /a\n500 /b".lines();
    let header: Vec<_> = lines.by_ref().take(1).collect();
    assert_eq!(header, ["status route"]);
    assert_eq!(lines.count(), 2);
}
```

`take` 消耗接收者。使用 `by_ref()` 后，它消耗的是迭代器的可变引用，迭代器本身仍然可用。如果只取一行，直接调用 `lines.next()` 更简单。

</details>
