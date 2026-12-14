# 1. 从 Java 到 Rust

## 这批数据归谁？

请求处理器收集了一批路径，交给报表程序后就准备处理下一批。先猜猜最后一行会打印什么：

```java
var batch = new java.util.ArrayList<String>();
batch.add("/orders");
var report = batch;
batch.clear();
System.out.println(report.size());
```

结果是 `0`。Java 赋值和传参都是按值进行的，这里复制的值是引用。两个变量指向同一个列表。垃圾收集器能让可达的列表继续存活，却不知道报表程序想要一份快照。

照着翻译成 Rust 试试。**下面的例子预期编译失败。**

```rust,compile_fail
fn main() {
    let mut batch = vec![String::from("/orders")];
    let report = batch;
    batch.clear();
    println!("{}", report.len());
}
```

编译器提示你借用了已经移动的值。`Vec<String>` 拥有其中的元素。赋值把向量的所有权转给了 `report`，此时 `batch` 不再持有可用的值。移动向量不会逐个复制字符串。`mut` 允许修改，却不能让你继续使用已交出去的值。

```mermaid
graph LR
    A[Java batch] --> L[同一个可变列表]
    B[Java report] --> L
    C[Rust batch] -->|移动| D[Rust report]
    D --> V[拥有的向量]
```

如何修复取决于报表的工作方式。如果同步生成报表，让函数先读完数据，再清空列表：

```rust
fn report(routes: &[String]) {
    println!("{} request(s)", routes.len());
}

fn main() {
    let mut batch = vec![String::from("/orders")];
    report(&batch);
    batch.clear();
    assert!(batch.is_empty());
}
```

`&[String]` 是对一段连续字符串序列的借用，也叫**切片引用**。调用者可以借出整个向量或其中一段。函数无权清空向量，也不能无限期保留这份借用。

如果报表要在后台处理，可以把整批数据交出去，自己从空向量开始：

```rust
fn main() {
    let mut batch = vec![String::from("/orders")];
    let report = std::mem::take(&mut batch);
    batch.push(String::from("/health"));
    assert_eq!(report[0], "/orders");
    assert_eq!(batch[0], "/health");
}
```

`take` 把原向量替换为默认值，也就是空向量。原来分配的内存归报表程序所有。Java 的 `List.copyOf(batch)` 解决的是另一个问题：它保留原列表，同时提供一份不可修改的元素引用快照。

## 离开 JVM 后，哪些习惯需要调整？

Java 和 Rust 都会在运行前检查类型。Rust 还要求你说明**引用在多长时间内有效**，以及**谁能修改它指向的数据**。即使程序只有一个线程，这些规则也会影响函数调用。

| 关注点 | 常见 Java 应用 | 常见 Rust 程序 |
|---|---|---|
| 部署 | 字节码加兼容的 JVM | 为目标平台编译的原生程序，可能依赖系统库 |
| 内存回收 | 按可达性进行垃圾回收 | 值被丢弃时运行析构逻辑，共享所有权需要显式表达 |
| 文件句柄 | `try`-with-resources | `File` 被丢弃时关闭文件，重要的写入错误仍需显式处理 |
| 优化时机 | JIT 可优化执行频繁的路径 | 通常在编译期为泛型生成具体实现 |

短时间运行、需要分发到没有 JVM 的机器上的小工具，很适合用 Rust。对于 JVM 已调优、依赖成熟且时间大多花在等待数据库的服务，迁移收益可能很小。把启动时间、内存占用和稳定运行时的吞吐量分开测量。[第 15 章](ch15-migration-patterns.md)会介绍如何公平比较两个版本。

## 练习：选择参数类型

要实现三个操作：打印批次大小、移除最后一条路径、把整批数据交给一个在调用者返回后仍要工作的队列。`&[String]`、`&mut Vec<String>` 和 `Vec<String>` 分别适合哪一个？

<details>
<summary>参考答案</summary>

打印只需共享借用切片 `&[String]`。移除元素会改变向量长度，需要 `&mut Vec<String>`，仅能修改元素还不够。队列要在调用者返回后继续处理数据，应接管 `Vec<String>`。三种操作都不需要克隆字符串。

</details>
