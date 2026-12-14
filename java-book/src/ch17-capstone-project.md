# 17. 综合实战：日志统计命令行工具

## 先写验收条件

回到导读里的问题：哪些路径返回过服务端错误？各有几次？这次我们从标准输入逐行读取，既可以接收文件重定向，也可以接收上游命令的输出。

```text
200 /health
503 /orders
500 /orders
404 /missing
```

预期标准输出只有一行：`/orders 2`。在写代码之前，先约定输入不完美时程序应该怎么做。

| 情况 | 处理方式 |
|---|---|
| 空行或只有空白 | 跳过，仍计入物理行号 |
| 非空行 | 按空白切分，必须恰好有状态码和路径两个字段 |
| 状态码 | 恰好三个 ASCII 数字，范围 `100..=599` |
| 路径 | 以 `/` 开头，假设上游已脱敏并去掉查询参数，按原文区分大小写 |
| 有效记录 | 只统计 `500..=599`，按路径升序输出 |
| 格式错误 | 将行号和原因写入标准错误，继续处理，正常读完仍返回成功 |
| 读写失败，包括非法 UTF-8 | 返回错误，进程以非零状态退出 |

## 搭建项目

```bash
cargo new --edition 2021 route-summary
cd route-summary
```

只用标准库。把解析和统计放进库，主程序只负责连接标准流。可以先照着流程图独立实现，再对照下面的参考代码。

```mermaid
flowchart TD
    A[读取一行] --> B{到达文件末尾吗}
    B -->|是| C[按路径输出计数]
    B -->|否| D{解析记录}
    D -->|空行或非服务端错误| A
    D -->|格式错误| E[向标准错误写入行号与原因]
    D -->|服务端错误| F[更新路径计数]
    E --> A
    F --> A
```

## 第一步：解析、统计和输出

新建 `src/lib.rs`。先读 `parse` 的返回类型：`Err` 表示坏数据，`Ok(None)` 表示无需处理的空行，`Ok(Some(...))` 才包含有效记录。返回的路径借用当前行，不需要为每次请求复制一份字符串。

```rust,ignore
use std::collections::BTreeMap;
use std::io::{self, BufRead, Write};

fn parse(line: &str) -> Result<Option<(u16, &str)>, &'static str> {
    let mut fields = line.split_whitespace();
    let Some(raw) = fields.next() else {
        return Ok(None);
    };
    if raw.len() != 3 || !raw.bytes().all(|b| b.is_ascii_digit()) {
        return Err("状态码格式错误");
    }
    let code = raw.parse::<u16>().map_err(|_| "状态码格式错误")?;
    if !(100..=599).contains(&code) {
        return Err("状态码超出范围");
    }
    let route = fields.next().ok_or("缺少路径")?;
    if !route.starts_with('/') {
        return Err("路径必须以 / 开头");
    }
    if fields.next().is_some() {
        return Err("字段过多");
    }
    Ok(Some((code, route)))
}

pub fn summarize(
    mut input: impl BufRead,
    mut output: impl Write,
    mut errors: impl Write,
) -> io::Result<()> {
    let mut counts = BTreeMap::<String, u64>::new();
    let mut line = String::new();
    let mut number = 0_u64;

    loop {
        line.clear();
        if input.read_line(&mut line)? == 0 {
            break;
        }
        number += 1;
        match parse(&line) {
            Ok(Some((500..=599, route))) => {
                if let Some(count) = counts.get_mut(route) {
                    *count += 1;
                } else {
                    counts.insert(route.to_owned(), 1);
                }
            }
            Ok(_) => {}
            Err(reason) => writeln!(errors, "第 {number} 行：{reason}")?,
        }
    }

    for (route, count) in counts {
        writeln!(output, "{route} {count}")?;
    }
    errors.flush()?;
    output.flush()
}
```

这里有三个值得停下来推敲的选择：

1. `read_line` 会追加文本，所以每次读取前都要 `clear`。清空字符串保留了容量，下一行可以复用这块缓冲区。
2. `BTreeMap<String, u64>` 拥有路径。若存入借用当前行的 `&str`，下一轮就不能安全清空缓冲区。`get_mut(route)` 可以用借来的 `&str` 查找已有的 `String` 键，只有第一次遇到该路径才需要 `to_owned()`。代价是新键可能要查找两次。
3. 解析错误有明确的跳过策略；`read_line`、`writeln!` 和 `flush` 的 I/O 错误则通过 `?` 返回。这样读到半截的文件不会被当作成功读完。

## 第二步：连接标准流

把 `src/main.rs` 替换为：

```rust,ignore
use std::io::{self, BufWriter};

fn main() -> io::Result<()> {
    route_summary::summarize(
        io::stdin().lock(),
        BufWriter::new(io::stdout().lock()),
        io::stderr().lock(),
    )
}
```

库名中的下划线来自包名 `route-summary`。`main` 返回 `io::Result<()>`，未处理的 I/O 错误会让进程以失败状态退出。正常报告与诊断使用不同的输出流，因此调用方可以单独保存报表。

## 第三步：用内存输入做集成测试

新建 `tests/summary.rs`。不用启动子进程，就能同时检查标准输出和诊断内容。

```rust,ignore
use route_summary::summarize;

#[test]
fn counts_only_server_errors_in_key_order() {
    let input = "503 /z\r\n200 /a\n499 /b\n500 /a\n599 /z";
    let mut out = Vec::new();
    let mut err = Vec::new();
    summarize(input.as_bytes(), &mut out, &mut err).unwrap();
    assert_eq!(out, b"/a 1\n/z 2\n");
    assert!(err.is_empty());
}

#[test]
fn keeps_physical_line_numbers_and_continues() {
    let input = "\n0503 /a\n600 /a\n500\n503 /订单\n";
    let mut out = Vec::new();
    let mut err = Vec::new();
    summarize(input.as_bytes(), &mut out, &mut err).unwrap();
    assert_eq!(String::from_utf8(out).unwrap(), "/订单 1\n");
    assert_eq!(
        String::from_utf8(err).unwrap(),
        "第 2 行：状态码格式错误\n第 3 行：状态码超出范围\n第 4 行：缺少路径\n"
    );
}

#[test]
fn invalid_utf8_is_not_a_skippable_record() {
    let mut out = Vec::new();
    let err = summarize(&b"503 /ok\n\xff"[..], &mut out, Vec::new()).unwrap_err();
    assert_eq!(err.kind(), std::io::ErrorKind::InvalidData);
    assert!(out.is_empty());
}
```

## 第四步：验收

在项目根目录运行：

```bash
cargo test
printf '200 /health\n503 /orders\n500 /orders\n404 /missing\n' | cargo run --quiet
cargo build --release
printf '500 /b\n600 /bad\n503 /a\n' | ./target/release/route-summary 2> errors.txt
```

第一次运行应得到 `/orders 2`。第二次的标准输出应为：

```text
/a 1
/b 1
```

`errors.txt` 应只包含 `第 2 行：状态码超出范围`。再用空文件试一次，两个输出流都应该为空。

## 练习：处理带查询参数的输入

如果上游送来 `503 /orders?page=1` 和 `500 /orders?page=2`，希望只输出 `/orders 2`。怎样避免为每条请求创建临时字符串？

<details>
<summary>参考答案</summary>

在 `parse` 中完成字段校验后、返回记录前插入一行：

```rust,ignore
let route = route.split_once('?').map_or(route, |(path, _)| path);
```

返回的仍是输入行的切片，不会分配新字符串。新增一条集成测试，混合有查询参数和没有查询参数的路径，并确认结果不包含参数内容。

</details>

## 继续改进

逐行读取不代表内存占用固定。缓冲区会保留读过的最长行所需的容量，统计表还会随不同路径的数量增长。如果路径中带有大量订单编号，先确认业务上能否按路由模板聚合，再考虑分批落盘。动手优化前，先用[第 15 章](ch15-migration-patterns.md)的方法确认输出语义没有变化。
