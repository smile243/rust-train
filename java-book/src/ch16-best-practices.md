# 16. 测试与工程实践

## 把 JUnit 里的测试习惯带过来

Java 团队常把测试写在 `src/test/java`。Rust 可以把单元测试放在被测模块旁边，也可以在 `tests/` 下通过公开接口编写集成测试。两种位置检验的东西不同。

| 场景 | Rust 写法 | 适合验证 |
|---|---|---|
| JUnit 的 `@Test` | `#[test]` | 一个可独立运行的测试函数 |
| 参数化测试 | 遍历一张输入与期望值组成的表 | 连续范围和边界 |
| 包内实现测试 | `#[cfg(test)] mod tests` | 解析器等私有实现 |
| 公开 API 测试 | `tests/*.rs` | 外部调用者能否正确使用库 |
| 文档中的用法示例 | `///` 文档注释中的 Rust 代码块 | 示例与真实 API 是否一致 |

## 用表驱动测试说明边界

回到[第 8 章](ch08-crates-and-modules.md)的 `route-lab` 项目，新建 `tests/boundaries.rs`：

```rust,ignore
use route_lab::is_server_error;

#[test]
fn server_error_boundaries() {
    for (code, expected) in [
        (0, false),
        (499, false),
        (500, true),
        (599, true),
        (600, false),
        (u16::MAX, false),
    ] {
        assert_eq!(is_server_error(code), expected, "status = {code}");
    }
}
```

执行 `cargo test --test boundaries`。这个文件是独立的测试 crate，只能看到库公开的接口。把上界从 `599` 改成 `598` 再试，失败信息会指明输入为 `599`。修复后运行 `cargo test` 检查全部测试。

## 让文档示例也参与测试

把下列注释放在 `src/status.rs` 的 `pub fn is_server_error` 前面：

````rust,ignore
/// 判断状态码是否属于服务端错误。
///
/// ```
/// use route_lab::is_server_error;
/// assert!(is_server_error(503));
/// assert!(!is_server_error(404));
/// ```
````

执行 `cargo test --doc`。如果以后修改了函数名，却忘了同步更新注释，文档测试就能暴露问题。注意，文档测试通过 crate 的公开路径调用函数，不能依赖私有模块。

## 让输入输出可替换

在 Java 中，接受 `Reader` 和 `Writer` 的方法比直接读写 `System.in` 和 `System.out` 的方法更容易测试。Rust 中也一样。让核心函数接收 `BufRead` 和 `Write`，测试时传入字节切片与向量即可。

```rust
use std::io::{self, BufRead, Write};

pub fn number_lines(input: impl BufRead, mut output: impl Write) -> io::Result<()> {
    for (index, line) in input.lines().enumerate() {
        writeln!(output, "{}: {}", index + 1, line?)?;
    }
    output.flush()
}

fn main() -> io::Result<()> {
    let mut out = Vec::new();
    number_lines("甲\r\n乙".as_bytes(), &mut out)?;
    assert_eq!(String::from_utf8(out).unwrap(), "1: 甲\n2: 乙\n");
    Ok(())
}
```

这个例子同时覆盖了 Windows 换行符和末行没有换行符的情况。`writeln!` 与 `flush` 都可能失败，使用 `?` 将错误交给调用者。即使析构时会做清理，也不能靠析构向调用者报告最后一次刷新失败。

## 提交前的检查

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo build --release
```

格式检查失败时，运行 `cargo fmt` 再看改动。Clippy 提示可以帮助发现不必要的克隆或复杂的控制流，但不能替你决定业务规则。比如“只统计 5xx”并不等于“所有大于等于 500 的值都算”。

## 练习：测试输出失败

不写满磁盘，也不需要真实文件，怎样确认写入失败确实被返回给调用者？

<details>
<summary>参考答案</summary>

把 `number_lines` 放在库中，给它一个容量有限的可写切片。下面的测试可以直接放到定义该函数的模块中：

```rust,ignore
#[test]
fn reports_short_output() {
    let mut bytes = [0_u8; 2];
    let err = number_lines("503 /a".as_bytes(), &mut bytes[..]).unwrap_err();
    assert_eq!(err.kind(), std::io::ErrorKind::WriteZero);
}
```

切片只能接收两个字节。写满后，后续写入无法继续，`write_fmt` 会返回 `WriteZero`。这个测试验证的是错误传播，不依赖操作系统的文件权限。

</details>
