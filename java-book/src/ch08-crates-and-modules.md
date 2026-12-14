# 8. Crate 与模块

## 一个方法应该放在哪里？

Java 开发者可能把 `Status.isServerError` 放进工具类，再把类放进包，最终发布为 JAR。Rust 函数不必依附于类。这里需要分清三个层次：

| 单元 | 管理什么 | 示例 |
|---|---|---|
| Cargo 包（package） | 清单、版本和构建目标 | `route-lab/Cargo.toml` |
| Crate | 有独立根文件的编译单元 | `src/lib.rs` 是库的根，`src/main.rs` 是可执行程序的根 |
| 模块（module） | crate 内部的命名与可见性 | `lib.rs` 中的 `mod status;` |

一个包可以包含一个库和多个二进制目标。库和主程序即使在同一个目录里，仍属于不同的 crate。用 `main` 调用库，正好能从使用者的角度检验公开 API。

## 拆分第 2 章的项目

回到 `route-lab`，或者用 `cargo new --edition 2021 route-lab` 创建新项目。按下面的结构组织文件，无需修改 `Cargo.toml`。

```text
route-lab/
├── Cargo.toml
└── src/
    ├── lib.rs
    ├── status.rs
    └── main.rs
```

把分类规则和对应的测试一起放进 `src/status.rs`：

```rust,ignore
pub fn is_server_error(code: u16) -> bool {
    (500..=599).contains(&code)
}

#[cfg(test)]
mod tests {
    use super::is_server_error;

    #[test]
    fn checks_both_boundaries() {
        assert!(!is_server_error(499));
        assert!(is_server_error(500));
        assert!(is_server_error(599));
        assert!(!is_server_error(600));
    }
}
```

在 `src/lib.rs` 声明模块，只重新导出调用者需要的函数：

```rust,ignore
mod status;
pub use status::is_server_error;
```

把 `src/main.rs` 替换为下面的调用代码：

```rust,ignore
use route_lab::is_server_error;

fn main() {
    for arg in std::env::args().skip(1) {
        match arg.parse::<u16>() {
            Ok(code) => println!("{code}: {}", is_server_error(code)),
            Err(e) => eprintln!("{arg}: {e}"),
        }
    }
}
```

依次执行 `cargo test` 和 `cargo run --quiet -- 200 503`。程序应先打印 `200: false`，再打印 `503: true`。Cargo 默认把包名 `route-lab` 中的连字符换成下划线，因此 Rust 路径里用的是 `route_lab`。

## 声明和导入有什么区别？

`mod status;` 告诉编译器到哪里找子模块。仅把文件放在 `src/` 下，并不会自动把它加入库。`use` 将已有路径引入作用域，`pub use` 还将它公开给调用者。如果在 `main.rs` 也写一遍 `mod status;`，这个模块会在另一个 crate 里再编译一次。两份模块中声明的同名类型会被视为不同的类型。

| 路径或修饰符 | 含义 |
|---|---|
| `crate::` | 从当前 crate 的根开始，`main.rs` 和 `lib.rs` 各有自己的根 |
| `super::` | 从父模块开始 |
| `self::` | 从当前模块开始 |
| `pub(crate)` | 当前 crate 内可见，同包的另一个二进制 crate 也无法访问 |
| `pub` | 对外公开，前提是调用者有可见路径能访问它 |

字段有各自的可见性。公开结构体、隐藏字段，可以要求外部调用者通过校验函数创建值。[第 11 章](ch11-from-and-into-traits.md)会演示这个做法。

## 练习：重命名内部模块

把 `src/status.rs` 改名为 `src/http.rs`，不要改动 `main.rs`。需要修改哪几行？如何确认主程序没有依赖内部模块名？

<details>
<summary>参考答案</summary>

把 `lib.rs` 的两行改成 `mod http;` 和 `pub use http::is_server_error;`。运行 `cargo test` 和 `cargo check --all-targets`。调用者仍然导入 `route_lab::is_server_error`。如果试图通过 `route_lab::status::...` 导入，即使改名前也会失败，因为 `status` 是私有模块。

</details>
