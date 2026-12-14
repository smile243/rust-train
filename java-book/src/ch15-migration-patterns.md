# 15. 从 Java 逐步迁移到 Rust

## 划定可验证的迁移范围

假设一个 Java 服务每天处理大量访问日志。一次排查发现，新旧报表对 `0503 /orders` 的统计结果不同。应先决定哪份报表符合业务规则，再谈用哪种语言重写。

先只迁移“从一行文本提取状态码”这个函数。日志采集、用户权限、报表存储都留在 Java 端。输入、输出和错误行为都明确后，既可以单独测试 Rust 实现，也能在出现分歧时继续使用旧实现。

| 接入方式 | 适用情况 | 需要付出的代价 |
|---|---|---|
| 独立命令行程序 | 离线任务，标准输入输出就够用 | 分发原生程序，处理退出码和进程间通信 |
| JNI 动态库 | 必须在现有 JVM 进程内直接调用 | 管理平台依赖、线程与对象引用，原生故障可能影响整个 JVM |
| 独立服务 | 多个调用方需要共享计算能力 | 定义协议，处理网络超时、部署和版本兼容 |

本书最终选择命令行程序，因为现有日志文件可以直接送入它，两个版本也能独立运行和比对。若必须留在 JVM 内，先做[第 14 章的 JNI 实验](ch14-unsafe-rust-and-ffi.md)，再考虑按批次调用。

## 用同一组输入做差分测试

差分测试把一份输入交给两个实现，再比较输出。先用 Java 17 写一个参考实现，保存为 `StatusCheck.java`：

```java
public class StatusCheck {
    static String classify(String raw) {
        if (!raw.matches("[0-9]{3}")) return "invalid";
        int code = Integer.parseInt(raw);
        if (code < 100 || code > 599) return "invalid";
        return code >= 500 ? "server" : "other";
    }

    public static void main(String[] args) {
        for (String raw : args) {
            System.out.println(raw + ": " + classify(raw));
        }
    }
}
```

Rust 版保存为同目录下的 `status_check.rs`。先校验原始文本，再判断数值范围：

```rust
fn classify(raw: &str) -> &'static str {
    if raw.len() != 3 || !raw.bytes().all(|b| b.is_ascii_digit()) {
        return "invalid";
    }
    match raw.parse::<u16>() {
        Ok(100..=499) => "other",
        Ok(500..=599) => "server",
        _ => "invalid",
    }
}

fn main() {
    for raw in std::env::args().skip(1) {
        println!("{raw}: {}", classify(&raw));
    }
}
```

在使用 UTF-8 的 Bash 或 Zsh 终端中运行以下命令。`set --` 把测试值设为位置参数，`"$@"` 保证两次调用接收完全相同的参数，包括最后一个空字符串。如果 Java 输出中的全角数字变成了 `???`，先用 `locale -a` 查找系统支持的 UTF-8 区域设置，再在当前终端设置相应的 `LC_ALL`，例如 `export LC_ALL=en_US.UTF-8`。

```bash
javac -encoding UTF-8 StatusCheck.java
rustc --edition 2021 status_check.rs
set -- 099 100 499 500 599 600 +503 0503 ５０３ ""
java StatusCheck "$@" > java.out
./status_check "$@" > rust.out
diff -u java.out rust.out
```

预期 `diff` 没有输出。删掉 Rust 版的第一个 `if`，重新编译并比较。现在 `+503` 和 `0503` 都被判为 `server`，但 Java 版仍判为 `invalid`。数值一样不代表输入格式一样；只测正常数字会漏掉这个差异。

## 从固定样本到真实流量

```mermaid
flowchart LR
    A[脱敏样本] --> B[Java 参考实现]
    A --> C[Rust 候选实现]
    B --> D[比较输出与错误]
    C --> D
    D --> E[分歧样本加入回归测试]
```

1. **固定输入契约。** 写清楚字符集、换行符、允许的空白、错误分类和输出排序。明确是否保留查询参数，避免把含敏感信息的 URL 写进报告。
2. **只比较，不重复写入。** 在一小批脱敏样本上同时运行两个版本，仍由旧程序发布报表。比较每条路径的计数和拒绝记录数，而不只是总数。
3. **把分歧变成测试。** 先判断是旧行为必须兼容、旧实现有缺陷，还是新实现有缺陷。把能复现问题的最小样本加入测试。
4. **小范围切换。** 先切一组离线任务，保留回到 Java 版的开关。发现未解释的计数差异，就暂停扩大范围。

## 性能应该怎么比？

上一节的程序适合验证语义，不适合得出性能结论。输入只有十个短字符串，结果很容易被进程启动和终端输出主导。

测命令行工具时，可以把启动和文件读取计入总耗时；测长期运行的服务时，则要区分 JVM 预热和稳定阶段。Rust 使用 `cargo build --release` 构建，双方使用同一份输入、相同的输出目标和并发度。分别记录耗时、峰值内存和处理行数，确认结果一致再比较速度。如果瓶颈在磁盘，换掉解析器未必会改善总耗时。

## 练习：两份结果顺序不同，算不算缺陷？

两个版本输出的路径和次数一样，仅行序不同。应该修改测试，还是修改程序？

<details>
<summary>参考答案</summary>

先查输出契约。如果只要求按路径汇总，测试可以解析后比较映射，但要先拒绝重复的输出键，避免后写入的值覆盖前面的错误。如果要求生成可直接比较的报表，就应规定排序规则并修改程序。第 17 章采用 `BTreeMap`，让 Rust 版按键稳定输出。跨语言比较还要注意，Java 字符串默认按 UTF-16 码元排序，Rust 的 `str` 按 UTF-8 字节序比较；包含补充平面字符时，两者顺序可能不同。

</details>
