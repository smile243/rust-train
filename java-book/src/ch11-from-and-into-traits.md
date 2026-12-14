# 11. 类型转换：From、Into 与 TryFrom

## 校验一次，让类型保证后续使用有效

Java 的 record 可以通过紧凑构造器拒绝非法状态码：

```java
record Status(int value) {
    Status {
        if (value < 100 || value > 599) {
            throw new IllegalArgumentException("invalid status: " + value);
        }
    }
}
```

Rust 可以用字段私有的元组结构体实现同样的约束。在转换签名中明确可能失败，还能告诉调用者如何处理错误。选择哪种 trait，取决于转换方向以及转换能否失败。

| 转换 | 要实现的 trait | 调用方式 |
|---|---|---|
| 合法状态码转数字 | `From<Status> for u16` | `u16::from(status)` 或 `let n: u16 = status.into();` |
| 任意数字转已校验的状态码 | `TryFrom<u16> for Status` | `Status::try_from(n)` 或 `n.try_into()` |
| 文本转不借用输入的值 | `FromStr for Status` | `text.parse::<Status>()` |
| 只读文本，不接管所有权 | 通常不需要转换 trait | 接收 `&str` |

实现 `From` 就自动获得对应的 `Into` 实现。`TryFrom` 和 `TryInto` 也是这样。不要在 `From` 里用 panic 处理普通的非法输入。

```rust
mod http {
    use std::str::FromStr;

    #[derive(Clone, Copy, Debug, PartialEq, Eq)]
    pub struct Status(u16);

    #[derive(Debug, PartialEq)]
    pub enum Error { Syntax, Range(u16) }

    impl TryFrom<u16> for Status {
        type Error = Error;

        fn try_from(n: u16) -> Result<Self, Self::Error> {
            if (100..=599).contains(&n) {
                Ok(Self(n))
            } else {
                Err(Error::Range(n))
            }
        }
    }

    impl From<Status> for u16 {
        fn from(status: Status) -> Self { status.0 }
    }

    impl FromStr for Status {
        type Err = Error;

        fn from_str(s: &str) -> Result<Self, Self::Err> {
            if s.len() != 3 || !s.bytes().all(|b| b.is_ascii_digit()) {
                return Err(Error::Syntax);
            }
            let n = s.parse::<u16>().map_err(|_| Error::Syntax)?;
            Self::try_from(n)
        }
    }
}

fn main() {
    use http::{Error, Status};
    let status: Status = "503".parse().unwrap();
    let n: u16 = status.into();
    assert_eq!(n, 503);
    assert_eq!(Status::try_from(600), Err(Error::Range(600)));
    assert_eq!("+503".parse::<Status>(), Err(Error::Syntax));
    assert_eq!("099".parse::<Status>(), Err(Error::Range(99)));
}
```

试着在 `main` 中构造 `http::Status(999)`。类型是公开的，但构造器在外部不可访问。`http` **模块内部**仍然能创建非法值，因此这个模块应保持小巧。关联类型 `Error` 规定了这对源类型和目标类型之间转换时的错误类型。

为什么要先检查文本？无符号整数解析允许前导 `+` 和前导零，但我们的格式要求恰好三个 ASCII 数字。转成整数后再检查范围，已经无法区分 `0503` 和 `503`。

## 需要保存时才接管所有权

```rust
struct SavedRoute(String);

impl SavedRoute {
    fn new(route: impl Into<String>) -> Self {
        Self(route.into())
    }
}

fn main() {
    let from_literal = SavedRoute::new("/health");
    let owned = String::from("/orders");
    let from_owner = SavedRoute::new(owned);
    assert_eq!(from_literal.0, "/health");
    assert_eq!(from_owner.0, "/orders");
}
```

传入字面量时需要把内容复制到新分配的存储空间。传入 `String` 时直接移动，不复制内容。`SavedRoute` 要保留文本，所以 `impl Into<String>` 很合适。如果函数只检查前缀，接收 `&str` 即可。

## 练习：消除转换歧义

为什么 `let value = "503".parse()?;` 有时需要标注类型？写一个函数，先解析为 `u16`，再不用 `as` 把它拓宽到 `u64`。

<details>
<summary>参考答案</summary>

```rust
fn widen(text: &str) -> Result<u64, std::num::ParseIntError> {
    let value: u16 = text.parse()?;
    Ok(value.into())
}

fn main() {
    assert_eq!(widen("65535").unwrap(), 65535);
    assert!(widen("65536").is_err());
}
```

多种整数类型都能转换为 `u64`。函数返回类型约束的是 `into` 的目标类型，无法唯一确定 `parse` 产生的中间类型。第二条断言验证了较窄的取值范围确实生效。

</details>
