# Java 程序员的 Rust 教程

假设一个 Java 服务为每次请求写一行日志。排查故障时，你想用一条命令回答：**哪些路径出现了服务端错误？各有多少次？**

```text
200 /health
503 /orders
500 /orders
404 /missing
```

答案是 `/orders 2`。要算出这个结果，你会碰到几个很能体现 Java 和 Rust 差异的问题：复用输入缓冲区之后，统计表还能引用原来的路径吗？缺少状态码怎么办？两个线程能不能各自计数，避免争用同一把锁？

这本书适合熟悉 Java 集合、异常和 Lambda 表达式的开发者。对照代码以 **Java 17** 为准，不使用预览特性。Rust 示例只依赖标准库，使用 Rust 1.85 或更新的稳定版即可。学习 Rust 不需要 JVM；运行 Java 对照程序或 JNI 实验时才需要 JDK。

## 学习路线

| 章节 | 学完后试着完成 |
|---|---|
| [1. 从 Java 到 Rust](ch01-introduction-and-motivation.md)、[2. Cargo](ch02-getting-started.md) | 运行程序，故意让测试失败，再修复它。 |
| [3. 类型](ch03-built-in-types-and-variables.md)、[4. 控制流](ch04-control-flow.md) | 解释字符串长度的差异，正确处理状态码边界。 |
| [5. 集合](ch05-data-structures-and-collections.md)、[6. 枚举](ch06-enums-and-pattern-matching.md) | 统计路径次数，区分字段缺失和字段为空。 |
| [7. 所有权](ch07-ownership-and-borrowing.md) | 判断何时接管、借用或克隆字符串。建议单独留一段时间练习。 |
| [8. 模块](ch08-crates-and-modules.md)、[9. 错误处理](ch09-error-handling.md) | 写一个小型库，不抛异常也能向调用者说明输入错在哪里。 |
| [10. Trait](ch10-traits-and-generics.md)、[11. 类型转换](ch11-from-and-into-traits.md)、[12. 迭代器](ch12-closures-and-iterators.md) | 在入口校验一次数据，再按规则筛选已经通过校验的值。 |
| [13. 并发](ch13-concurrency.md)、[14. JNI](ch14-unsafe-rust-and-ffi.md) | 让线程借用局部数据，从 Java 调用 Rust 函数。 |
| [15. 迁移](ch15-migration-patterns.md)、[16. 测试](ch16-best-practices.md) | 在切换流量前发现新旧实现的行为差异。 |
| [17. 综合实战](ch17-capstone-project.md) | 构建并测试一个从标准输入读取日志的统计工具。 |

大部分 Rust 代码块可以独立运行，在电子书里或 [Rust Playground](https://play.rust-lang.org/) 中试一试。注明文件路径的代码应放进本地 Cargo 项目。Java 片段按上下文放在类中或方法体内。标有“预期编译失败”的例子，请先读编译器诊断，再看修复方法。

做练习时先收起参考答案。做完后，改一个可能暴露 Java 思维惯性的输入，例如含中文的路径、空文件或状态码 `600`。

## Java 与 Rust 速查

| Java 中的习惯 | Rust 中的选择 | 先问自己 |
|---|---|---|
| 传入 `String` | `&str` 或 `String` | 被调用方需要保留这段文字吗？ |
| 返回 `Optional<T>` | `Option<T>` | 缺失是正常情况，还是需要说明原因？ |
| 声明 `throws` | `Result<T, E>` | 调用方能从哪些错误中恢复？ |
| 实现接口 | `impl Trait for Type` | 哪些行为会随实现变化？ |
| 调用 `.stream()` | `.iter()` 或 `.into_iter()` | 之后还要使用原集合吗？ |
| 加 `synchronized` | 先尝试拆分任务 | 是否真的需要并发写同一份状态？ |

读[标准库文档](https://doc.rust-lang.org/std/)时，先看方法的接收者。`self`、`&self` 和 `&mut self` 能告诉你，调用方法会拿走这个值、只读借用它，还是独占借用它。
