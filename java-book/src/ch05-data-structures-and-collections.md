# 5. 数据结构与集合

## 把 record 的数据和行为一起迁移

```java
record Request(int status, String route) {
    boolean failed() { return status >= 500 && status <= 599; }
}
```

Java 的 record 自动获得规范构造器、访问器、`equals`、`hashCode` 和 `toString`。Rust 把字段写在 `struct` 里，把方法放进 `impl` 块。需要哪些额外行为，可以自己选择派生。

```rust
#[derive(Debug, PartialEq, Eq, Hash)]
struct Request {
    status: u16,
    route: String,
}

impl Request {
    fn new(status: u16, route: String) -> Self {
        Self { status, route }
    }

    fn failed(&self) -> bool {
        (500..=599).contains(&self.status)
    }
}

fn main() {
    let request = Request::new(503, String::from("/orders"));
    assert!(request.failed());
    println!("{request:?}");
}
```

这里的 `Self` 指 `Request`。`new` 是一个用 `::` 调用的普通关联函数，不是特殊构造器。`Self { status, route }` 使用同名字段简写。`failed` 借用接收者，因此调用后还能打印它。`Debug` 提供诊断用的 `{:?}` 格式，面向用户的展示格式需另行设计。

`#[derive(PartialEq, Eq, Hash)]` 根据字段派生相等性比较和哈希计算。如果把请求放进集合，状态码和路径都相同的两次请求会被视为同一个键。这也许适合缓存，却会让请求计数出错。先想清楚要统计什么，再选键。

## 定长数组、可增长向量和借用视图

```rust
fn bounds(codes: &[u16]) -> Option<(u16, u16)> {
    Some((*codes.iter().min()?, *codes.iter().max()?))
}

fn main() {
    let fixed = [200, 503, 404];
    let mut history = vec![200, 503];
    history.push(404);
    assert_eq!(bounds(&fixed), bounds(&history));
    assert_eq!(bounds(&history[1..]), Some((404, 503)));
    assert_eq!(bounds(&[]), None);
    assert_eq!(history.get(3), None);
}
```

`[u16; 3]` 把长度也写进了类型。`Vec<u16>` 像 `ArrayList<Integer>` 一样能增长，但直接存储整数，无需装箱。`&[u16]` 可以从两者借用一段连续数据。`bounds` 用元组返回最小值和最大值，切片为空时 `?` 会提前返回 `None`。`min` 和 `max` 各遍历一次，数据量大时可以改为一趟扫描。

`get` 返回可选引用；这里直接写 `history[3]` 会触发 panic。确定下标有效时再用索引，需要访问全部元素时优先使用迭代器。

## 从 `Map.merge` 到 `entry`

```java
var counts = new java.util.HashMap<String, Long>();
for (String route : java.util.List.of("/orders", "/health", "/orders")) {
    counts.merge(route, 1L, Long::sum);
}
```

```rust
use std::collections::HashMap;

fn main() {
    let routes = ["/orders", "/health", "/orders"];
    let mut counts = HashMap::<&str, u64>::new();
    for route in routes {
        let counter = counts.entry(route).or_insert(0);
        *counter += 1;
    }
    assert_eq!(counts.get("/orders"), Some(&2));
    assert_eq!(counts.get("/unknown"), None);
}
```

`entry` 表示一个可能已有值、也可能空缺的条目。`or_insert(0)` 在缺失时插入零，无论是否插入都返回计数值的可变引用。`*counter` 访问引用背后的数字。也可以用 `or_default()`，因为 `u64::default()` 就是零。

这里的键引用字符串字面量。最终的命令行工具会逐行读取临时文本，因此统计表需要自己持有 `String` 键。不要求顺序时用 `HashMap`，需要按键排序时用 `BTreeMap`，类似 Java 中 `HashMap` 和 `TreeMap` 的选择。

## 练习：按状态码分组

构造一个按状态码排序的映射，每个状态码关联一组路径。保留重复请求和组内原始顺序。

<details>
<summary>参考答案</summary>

```rust
use std::collections::BTreeMap;

fn main() {
    let rows = [(503, "/a"), (200, "/b"), (503, "/a")];
    let mut groups: BTreeMap<u16, Vec<&str>> = BTreeMap::new();
    for (code, route) in rows {
        groups.entry(code).or_default().push(route);
    }
    assert_eq!(groups.keys().copied().collect::<Vec<_>>(), [200, 503]);
    assert_eq!(groups[&503], ["/a", "/a"]);
}
```

这里的默认值是空向量。换成集合会消除重复项，回答的就不是原来的问题了。

</details>
