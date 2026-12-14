# 2. 用 Cargo 创建第一个项目

## 从 Maven、Gradle 到 Cargo

用 [rustup](https://rustup.rs/) 安装 Rust，重新打开终端，检查工具并创建项目：

```bash
rustc --version
cargo --version
rustup component add rustfmt clippy
cargo new --edition 2021 route-lab
cd route-lab
cargo run
```

`rustup` 管理工具链，`rustc` 编译 Rust 代码，Cargo 负责构建。`--edition 2021` 选择这个包遵循的语言规则，不会锁定编译器版本。显式指定 edition 能让新项目和书中示例保持一致。

| 在 Java 项目里常做的事 | Cargo 命令 | 结果 |
|---|---|---|
| 边写边检查 | `cargo check` | 检查类型和借用，不生成最终可执行文件 |
| `mvn package` 或 `gradle assemble` | `cargo build` | 本项目的调试版程序位于 `target/debug/` |
| 运行主类 | `cargo run -- 503` | `--` 后的参数交给程序 |
| 运行测试 | `cargo test` | 显示测试名、失败信息和断言值 |
| 构建性能测试版本 | `cargo build --release` | 优化后的程序位于 `target/release/` |
| 格式化与静态检查 | `cargo fmt` 和 `cargo clippy` | 统一格式并给出类型检查之外的建议 |

`Cargo.toml` 是包的配置清单。`Cargo.lock` 记录实际选定的依赖版本，应用项目应将其提交到版本库。`src/main.rs` 是程序入口，不需要声明一个与文件同名的公开类。

## 判断一个状态码

把 `src/main.rs` 替换为以下程序。先读取一个命令行参数，暂时不读日志文件。

```rust
fn is_server_error(status: u16) -> bool {
    (500..=599).contains(&status)
}

fn main() {
    let arg = std::env::args().nth(1).unwrap_or_default();
    match arg.parse::<u16>() {
        Ok(code) => println!("server error: {}", is_server_error(code)),
        Err(_) => eprintln!("expected an unsigned 16-bit integer"),
    }
}
```

运行 `cargo run --quiet -- 503`，应看到 `server error: true`。再试试 `600`、`-1` 和不传参数。`600` 能存进 `u16`，但不属于服务端错误；另外两种输入无法解析。当前版本打印错误后仍以成功状态退出，[综合实战](ch17-capstone-project.md)会进一步处理退出码。

与 `public static void main(String[] args)` 相比，注意三个细节：

1. `std::env::args()` 返回迭代器，第一项通常是程序名。Java 的 `args[0]` 对应这里的 `.nth(1)`。
2. `parse::<u16>()` 指定解析的目标类型。它返回成功值或错误值，不会抛出 `NumberFormatException`。
3. `println!` 是宏，编译器会检查格式字符串和参数是否匹配。`eprintln!` 把诊断写到标准错误流。

## 第一个回归测试

把下面的模块追加到同一文件。单元测试可以访问父模块的私有函数，无需引入 JUnit 或配置测试运行器。

```rust,ignore
#[cfg(test)]
mod tests {
    use super::is_server_error;

    #[test]
    fn includes_both_ends() {
        assert!(is_server_error(500));
        assert!(is_server_error(599));
        assert!(!is_server_error(600));
    }
}
```

运行 `cargo test`。把 `..=` 改成 `..` 再测一次。`599` 对应的断言会失败，因为 `..` 不包含上界。继续前记得把等号加回去。

## 练习：区分缺少参数和参数格式错误

让程序分别报告这两种情况。用 `cargo run --quiet` 和 `cargo run --quiet -- bad` 验证。

<details>
<summary>参考答案</summary>

把 `main` 中第一条语句替换为下方代码，保留原有的 `match` 解析逻辑。

```rust,ignore
let Some(arg) = std::env::args().nth(1) else {
    eprintln!("usage: route-lab STATUS");
    return;
};
```

原先的 `unwrap_or_default()` 把缺失的参数变成空字符串，之后就无法判断调用者是否显式传入了空字符串。在决定如何处理之前，先保留这两种情况的区别。

</details>
