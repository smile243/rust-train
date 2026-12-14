# 9. 错误处理

## 坏数据和 I/O 故障要分开处理

Java 的 `BufferedReader.readLine()` 声明了 `IOException`，而 `Integer.parseInt` 可能抛出非受检异常 `NumberFormatException`。常见需求是跳过格式错误的记录，但文件读不下去时必须终止。循环里一个笼统的 `catch (Exception e)` 可能把两类错误都吞掉。

Rust 可以用不同的返回类型表达这几个判断：

| 要回答的问题 | 类型 | 含义 |
|---|---|---|
| 还有下一行吗？ | `Option<T>` | `None` 表示输入已结束 |
| 这一行能读出来吗？ | `std::io::Result<String>` | `Err` 携带 I/O 错误 |
| 记录格式正确吗？ | `Result<Request, ParseError>` | `Err` 描述文本中的问题 |

`Result<T, E>` 是枚举，变体是 `Ok(T)` 和 `Err(E)`。它不是受检异常，而是可以保存、转换和返回的值。忽略 `Result` 通常会触发警告，不会自动抛出异常。

## 逐项校验输入

第一版解析器只接受两个由空白分隔的字段。[第 11 章](ch11-from-and-into-traits.md)会进一步限制数字格式。

```rust
#[derive(Debug, PartialEq)]
enum ParseError {
    MissingStatus,
    BadNumber,
    OutOfRange(u16),
    MissingRoute,
    BadRoute,
    ExtraField,
}

fn parse(line: &str) -> Result<(u16, &str), ParseError> {
    let mut fields = line.split_whitespace();
    let raw = fields.next().ok_or(ParseError::MissingStatus)?;
    let code = raw.parse::<u16>().map_err(|_| ParseError::BadNumber)?;
    if !(100..=599).contains(&code) {
        return Err(ParseError::OutOfRange(code));
    }
    let route = fields.next().ok_or(ParseError::MissingRoute)?;
    if !route.starts_with('/') {
        return Err(ParseError::BadRoute);
    }
    if fields.next().is_some() {
        return Err(ParseError::ExtraField);
    }
    Ok((code, route))
}

fn main() {
    assert_eq!(parse("503 /orders"), Ok((503, "/orders")));
    assert_eq!(parse("x /orders"), Err(ParseError::BadNumber));
    assert_eq!(parse("600 /orders"), Err(ParseError::OutOfRange(600)));
    assert_eq!(parse("503"), Err(ParseError::MissingRoute));
}
```

`ok_or` 把缺失字段转成具体错误。`map_err` 把数字解析错误翻译成解析器定义的错误类型。这次转换会丢失细节：数字溢出和非数字输入都变成了 `BadNumber`。如果调用者需要区分，就把原始错误作为字段保留下来。

## 把 `?` 理解为提前返回

当两边的错误类型相同时，`let n = raw.parse::<u16>()?;` 的控制流可以展开成下面的 `match`：

```rust
use std::num::ParseIntError;

fn parse_number(raw: &str) -> Result<u16, ParseIntError> {
    let n = match raw.parse::<u16>() {
        Ok(value) => value,
        Err(error) => return Err(error),
    };
    Ok(n)
}

fn main() {
    assert_eq!(parse_number("503").unwrap(), 503);
    assert!(parse_number("-1").is_err());
}
```

错误类型不同时，`?` 还可以通过 `From` 转换错误。它退出的是所在函数或闭包，不只是当前循环。它不会捕获 panic。`unwrap` 和 `expect` 遇到 `Err` 会触发 panic，适合测试或有充分依据确信不会出错的场景。

## 把处理策略留给调用方

```rust
use std::io::{self, BufRead};

fn sum_numbers(input: impl BufRead) -> io::Result<u64> {
    let mut total = 0_u64;
    for (i, row) in input.lines().enumerate() {
        let text = row?;
        match text.parse::<u16>() {
            Ok(n) => total += u64::from(n),
            Err(e) => eprintln!("line {}: {e}", i + 1),
        }
    }
    Ok(total)
}

fn main() -> io::Result<()> {
    assert_eq!(sum_numbers(&b"10\nbad\n20\n"[..])?, 30);
    assert!(sum_numbers(&b"10\n\xff\n"[..]).is_err());
    Ok(())
}
```

`BufRead` 让我们可以先用内存中的字节切片测试，以后再换成带缓冲的文件。非法 UTF-8 会在读取 `String` 时失败，根本走不到数字解析这一步。若直接对读行结果用 `.filter_map(Result::ok)`，就会丢掉这类错误，把不完整的总数当成完整结果。

## 练习：出错立即停止，报告行号

批量导入要求每行都是数字。解析失败时，返回包含行号的 `io::ErrorKind::InvalidData` 错误；原有 I/O 错误直接向上传递。

<details>
<summary>参考答案</summary>

```rust
use std::io::{self, BufRead};

fn read_numbers(input: impl BufRead) -> io::Result<Vec<u16>> {
    let mut numbers = Vec::new();
    for (i, row) in input.lines().enumerate() {
        let text = row?;
        let number = text.parse().map_err(|e| {
            io::Error::new(io::ErrorKind::InvalidData, format!("line {}: {e}", i + 1))
        })?;
        numbers.push(number);
    }
    Ok(numbers)
}

fn main() {
    let error = read_numbers(&b"10\nbad\n20"[..]).unwrap_err();
    assert_eq!(error.kind(), io::ErrorKind::InvalidData);
    assert!(error.to_string().contains("line 2"));
}
```

两个 `?` 分别表达了不同的决定。第一个传递现有的 `io::Error`，第二个传递刚刚构造的错误。

</details>
