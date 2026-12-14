# 4. 控制流与函数

## 让条件判断返回一个值

Java 的 `switch` 表达式可以直接生成要打印的标签。下面用整数除法按百位分组，`default` 处理 `100` 到 `599` 之外的值。

```java
static String classify(int status) {
    return switch (status / 100) {
        case 1, 2, 3 -> "other";
        case 4 -> "client";
        case 5 -> "server";
        default -> "invalid";
    };
}
```

Rust 能直接匹配范围。`if` 和 `match` 都是表达式。代码块最后一个表达式如果没有分号，它的值就是整个块的值。

```rust
fn classify(status: u16) -> &'static str {
    match status {
        100..=399 => "other",
        400..=499 => "client",
        500..=599 => "server",
        _ => "invalid",
    }
}

fn main() {
    let code = 503;
    let action = if classify(code) == "server" { "count" } else { "skip" };
    assert_eq!(action, "count");
    assert_eq!(classify(600), "invalid");
}
```

`fn` 声明函数，参数类型写在参数名后，返回类型写在 `->` 后。这里的标签是嵌入程序的字面量，整个运行期间都可以借用，所以类型为 `&'static str`。如果返回的是输入的一部分，借用通常没那么长。

试着在 `classify` 内的 `match` 结束大括号后加分号。函数体现在返回单元值 `()`，不再是字符串引用。分号丢弃了表达式的值。提前退出时可以用 `return`，函数末尾则不必写。

## 不用下标遍历

```rust
fn first_server_error(codes: &[u16]) -> Option<usize> {
    for (i, &code) in codes.iter().enumerate() {
        if (500..=599).contains(&code) {
            return Some(i + 1);
        }
    }
    None
}

fn main() {
    assert_eq!(first_server_error(&[200, 503, 500]), Some(2));
    assert_eq!(first_server_error(&[]), None);
}
```

`enumerate()` 为每项配上从零开始的序号。遍历共享切片得到引用，模式 `&code` 把小整数复制出来。序号加一就是读者习惯的行号。Java 有时用 `-1` 表示没找到，`Option<usize>` 则将“没找到”和所有合法位置明确分开。

| 意图 | Java | Rust |
|---|---|---|
| 逐项访问 | `for (var x : items)` | `for x in &items` 借用向量 |
| 遍历下标 | `for (int i = 0; i < n; i++)` | `for i in 0..n` |
| 条件成立时反复执行 | `while (ready())` | `while ready()` |
| 找到结果后退出 | `while (true)` 配合 `return` | `loop` 配合 `break 值` |

## 用循环找出表头

假设表头之前可能有空行。找到表头后，还要从紧接着的第一条记录继续读：

```rust
fn main() {
    let mut lines = "\n  \nstatus route\n503 /orders".lines();
    let header = loop {
        let Some(line) = lines.next() else { break None };
        if line.trim().is_empty() {
            continue;
        }
        break Some(line);
    };
    assert_eq!(header, Some("status route"));
    assert_eq!(lines.next(), Some("503 /orders"));
}
```

`let ... else` 要求 `else` 分支离开当前控制流，这里通过 `break` 跳出循环。所有带值的 `break` 必须返回相同类型。学完迭代器后，可以把这段搜索写成 `lines.find(|line| !line.trim().is_empty())`。

## 练习：遇到哨兵值就停止

统计第一个零之前的服务端错误次数，忽略其他非法数值。验证 `[499, 500, 599, 600, 0, 503]` 的结果是 `2`。

<details>
<summary>参考答案</summary>

```rust
fn count_before_zero(codes: &[u16]) -> usize {
    let mut count = 0;
    for &code in codes {
        match code {
            0 => break,
            500..=599 => count += 1,
            _ => continue,
        }
    }
    count
}

fn main() {
    assert_eq!(count_before_zero(&[499, 500, 599, 600, 0, 503]), 2);
    assert_eq!(count_before_zero(&[0, 500]), 0);
}
```

`break` 退出外层循环。`match` 分支不会继续执行下一个分支，无需像传统 Java `switch` 那样专门写 `break`。

</details>
