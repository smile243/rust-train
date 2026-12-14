# 10. Trait 与泛型

## 用接口表达变化的规则

客服团队想统计所有错误，值班团队只关注服务端错误。两组人共用同一套计数逻辑。在 Java 里，可以把策略作为接口传入：

```java
interface Policy {
    boolean accepts(int code);
    default String label() { return "custom"; }
}
record Between(int low, int high) implements Policy {
    public boolean accepts(int code) { return low <= code && code <= high; }
}
```

Rust 的实现写在类型声明之外。Trait（特征）描述行为，不会给类型带来继承的字段或父类构造器。

```rust
trait Policy {
    fn accepts(&self, code: u16) -> bool;
    fn label(&self) -> &str { "custom" }
}

struct Between { low: u16, high: u16 }

impl Policy for Between {
    fn accepts(&self, code: u16) -> bool {
        (self.low..=self.high).contains(&code)
    }
}

fn count<P: Policy>(codes: &[u16], policy: &P) -> usize {
    codes.iter().filter(|&&code| policy.accepts(code)).count()
}

fn main() {
    let server = Between { low: 500, high: 599 };
    let errors = Between { low: 400, high: 599 };
    assert_eq!(server.label(), "custom");
    assert_eq!(count(&[200, 404, 503], &server), 1);
    assert_eq!(count(&[200, 404, 503], &errors), 2);
}
```

`P: Policy` 类似 Java 的 `<P extends Policy>`。这里也可以把参数写成 `&impl Policy`。若多个参数必须是同一个具体类型，就给泛型参数取名。约束较长时，可以写进 `where` 子句。

`codes.iter()` 产出 `&u16`，而 `filter` 又把每一项的引用传给判断函数，因此模式写成 `&&code`。第 12 章会演示如何用 `.copied()` 简化它。

## 静态分发还是动态分发？

Rust 编译器通常会针对泛型函数使用的具体类型生成专门的机器码，这叫单态化。Java 泛型通常使用类型擦除，JVM 则可能在运行时优化方法调用。仅凭两种机制的区别不能断言哪一种更快。单态化也可能增加程序体积和编译时间。

要把不同类型的策略放进同一个集合，可以用 trait 对象，在运行时决定调用哪个实现：

```rust
trait Policy {
    fn accepts(&self, code: u16) -> bool;
}

struct Server;
struct Exact(u16);

impl Policy for Server {
    fn accepts(&self, code: u16) -> bool { (500..=599).contains(&code) }
}

impl Policy for Exact {
    fn accepts(&self, code: u16) -> bool { code == self.0 }
}

fn main() {
    let all = Server;
    let timeout = Exact(504);
    let rules: [&dyn Policy; 2] = [&all, &timeout];
    let hits: Vec<_> = rules.iter().map(|rule| rule.accepts(503)).collect();
    assert_eq!(hits, [true, false]);
}
```

`&dyn Policy` 借用一个值，通过方法表调用具体实现。`Box<dyn Policy>` 则拥有堆上分配的实现，适合让集合负责维持策略的生命周期。并非所有 trait 都能用作 trait 对象。例如，带有自身泛型参数的方法不能通过这个方法表分发，可用 `where Self: Sized` 将该方法限定为仅供大小已知的具体类型使用。

| 需求 | 可以先试试 |
|---|---|
| 同一种实现，边界可配置 | 普通结构体 |
| 调用者提供一种行为 | 泛型参数或闭包 |
| 备选项固定，需要穷尽处理 | 枚举 |
| 允许扩展，集合中实现类型不同 | `&dyn Trait` 或 `Box<dyn Trait>` |

## 组合与实现的一致性

给过滤器添加取反功能时，可以把原过滤器包起来，不需要继承。你能为标准库类型实现自定义 trait，也能为自己的类型实现标准库 trait。通常不能为外部类型实现外部 trait，否则两个库可能各自给出互不兼容的实现。用本地定义的包装类型，就有了可以定义行为的新类型。

## 练习：让任意策略取反

实现 `Not<P>`，不要依赖 `P` 的具体类型。测试连续取反两次是否恢复原来的结果。

<details>
<summary>参考答案</summary>

```rust
trait Policy {
    fn accepts(&self, code: u16) -> bool;
}

struct Not<P>(P);

impl<P> Policy for Not<P>
where
    P: Policy,
{
    fn accepts(&self, code: u16) -> bool { !self.0.accepts(code) }
}

struct Unavailable;
impl Policy for Unavailable {
    fn accepts(&self, code: u16) -> bool { code == 503 }
}

fn main() {
    let rule = Not(Not(Unavailable));
    assert!(rule.accepts(503));
    assert!(!rule.accepts(200));
}
```

`Not` 拥有内部策略。它不需要公共基类，编译器可以为不同的内部类型分别生成实现。

</details>
