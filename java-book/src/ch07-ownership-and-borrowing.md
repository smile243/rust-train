# 7. 所有权与借用

## 一行日志从哪里来，又归谁所有？

Java 方法可以返回指向局部创建的 `String` 对象的引用，因为返回后对象仍然可达。Rust 也能返回函数内创建的 `String`，这时调用者会接管它。Rust 不允许的是：返回一个**借用**，而它指向的局部字符串在函数返回时就会销毁。

```rust
fn make_line() -> String {
    let line = String::from("503 /orders");
    line
}

fn main() {
    let line = make_line();
    let status = 503_u16;
    let saved_status = status;
    let saved_line = line;
    assert_eq!(status, saved_status);
    println!("{saved_line}");
}
```

`u16` 实现了 `Copy`，赋值后两个绑定都可用。`String` 拥有可增长的缓冲区，没有实现 `Copy`。移动后，只有 `saved_line` 拥有该缓冲区。`String::clone` 会为内容分配一份独立的副本，但不是所有 `clone` 都如此：克隆引用计数指针时，多个指针仍共享同一块内存。

## 根据函数要做的事选择参数

| 函数签名 | 获得的权限 | 调用后原字符串还能用吗？ |
|---|---|---|
| `fn inspect(s: &str)` | 暂时读取文本 | 能 |
| `fn redact(s: &mut String)` | 独占修改字符串，包括长度 | 借用结束后能 |
| `fn enqueue(s: String)` | 保留、转移或丢弃字符串 | 不能通过已移出的绑定继续使用 |

```rust
fn redact(target: &mut String) {
    if let Some(start) = target.find('?') {
        target.truncate(start);
    }
}

fn main() {
    let mut target = String::from("/orders?page=2");
    let before = &target;
    println!("{} bytes before redaction", before.len());
    redact(&mut target);
    assert_eq!(target, "/orders");
}
```

`find` 返回落在字符边界上的字节偏移，正好可以传给 `truncate`。调用 `redact` 时，`before` 仍在作用域内，但最后一次使用已经结束。编译器可以让借用早于代码块结束。试着在调用之后再打印一次 `before`，这时共享借用和独占借用就会重叠。

```mermaid
flowchart LR
    A[持有 target] --> B[借用并查看内容]
    B --> C[最后一次使用 before]
    C --> D[独占借用并删除查询参数]
    D --> E[读取截短后的路径]
    E --> F[释放字符串]
```

## 为什么向量不让你保留那个引用？

**下面的例子预期编译失败。** 顺着诊断信息找出第一次借用和最后一次使用的位置。

```rust,compile_fail
fn main() {
    let mut routes = vec![String::from("/a")];
    let first = &routes[0];
    routes.push(String::from("/b"));
    println!("{first}");
}
```

Java 的 `ArrayList` 扩容时能把引用搬进新数组，而不移动引用指向的对象。`Vec<String>` 直接存储 `String` 值。向量增长时存放这些值的位置可能改变，指向原位置的引用就会失效。即使提前预留了足够容量，也不会改变 `push` 对独占借用的要求。

怎么修取决于 `first` 的实际含义：

- **查看插入前的第一项**：在 `push` 前打印。
- **查看插入后的第一项**：在 `push` 后调用 `routes.first()`。
- **保留独立快照**：如果后续任意修改都不应影响原文本，使用 `let first = routes[0].clone()`。

如果想同时修改切片中两个互不重叠的区域，可以这样让编译器确认它们彼此独立：

```rust
fn main() {
    let mut counts = [2, 7];
    let (left, right) = counts.split_at_mut(1);
    left[0] += right[0];
    right[0] = 0;
    assert_eq!(counts, [9, 0]);
}
```

## 生命周期描述引用之间的关系

下面的函数接收日志行和前缀。返回的切片来自日志行，不来自前缀：

```rust
fn after_prefix<'line>(line: &'line str, prefix: &str) -> Option<&'line str> {
    line.strip_prefix(prefix)
}

fn main() {
    let line = String::from("503 /orders");
    let route;
    {
        let prefix = format!("{} ", 503);
        route = after_prefix(&line, &prefix);
    }
    assert_eq!(route, Some("/orders"));
}
```

`'line` 把返回值的生命周期与第一个参数联系起来，不会延长任何值的存活时间。前缀可以在调用后立即销毁。只有一个借用输入时，Rust 通常可以省略这种标注，例如 `fn path_only(target: &str) -> &str`。

另一个**预期编译失败**的例子说明了为什么写一个更长的生命周期也无济于事：

```rust,compile_fail
fn bad_route<'a>() -> &'a str {
    let line = String::from("503 /orders");
    line.split_once(' ').unwrap().1
}

fn main() {
    println!("{}", bad_route());
}
```

调用者可能需要在函数返回后继续使用引用，那时局部变量 `line` 已经销毁。可以改为返回拥有数据的 `String`，或者让调用者提供文本，函数只从中借用。

## 临时记录可以借用，长期保存的键需要拥有数据

```rust
#[derive(Debug)]
struct Request<'a> {
    status: u16,
    route: &'a str,
}

fn main() {
    let mut buffer = String::from("503 /orders");
    let request = Request { status: 503, route: &buffer[4..] };
    assert_eq!(request.status, 503);
    let key = request.route.to_owned();
    buffer.clear();
    assert_eq!(key, "/orders");
}
```

这里的固定前缀恰好占四个字节。真实的解析器应按分隔符拆分。记录借用缓冲区，键则拥有自己的文本。这个边界正适合复制数据。[综合实战](ch17-capstone-project.md)会再优化一步，只在首次遇到某个键时分配字符串。

## 资源的生命周期

看到持有文件或锁守卫的 Rust 作用域时，可以联想 Java 的 `try`-with-resources。正常离开作用域时，包括通过 `?` 提前返回，局部变量会按声明的逆序被丢弃。**借用结束不代表所有者已经被丢弃。** 锁守卫即使完成了最后一次读取，仍可能持有锁。可以用内层代码块或 `drop(guard)` 在耗时操作前释放锁。

如果多个组件确实需要共同拥有一份数据，单线程可以考虑 `Rc<T>`，跨线程可以考虑 `Arc<T>`。引用计数管理的是存活时间，不负责协调并发写入。强引用形成环时可能泄漏；如果子节点不应延长父节点的寿命，可以用 `Weak` 反向引用父节点。

## 练习：只保留较长的那一行

输入两条借用的日志行，按字节长度返回较长的一条，相同时选第一条。任一输入销毁之后，还能继续用返回的引用吗？

<details>
<summary>参考答案</summary>

```rust
fn longer<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    let first = String::from("503 /a");
    let saved;
    {
        let second = String::from("500 /orders");
        saved = longer(&first, &second).to_owned();
    }
    assert_eq!(saved, "500 /orders");
    assert_eq!(longer("ab", "cd"), "ab");
}
```

在返回引用的使用期间，两个输入都必须有效。编译器无法保证运行时会选哪个分支。只把选中的那一行转为 `String`，就可以在两个借用共同的有效期结束后继续使用它。

</details>
