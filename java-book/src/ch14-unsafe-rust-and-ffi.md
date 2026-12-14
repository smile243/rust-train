# 14. Unsafe Rust 与 JNI

## 设计一个小型原生接口

假设日志读取器必须留在 Java 应用内。Java 本地接口（JNI）允许 JVM 调用原生库中的函数。本章将导出一个状态码分类函数，观察跨语言调用时实际传递的参数。这个实验用来学习调用约定。生产环境中，为每个数字单独跨一次语言边界，开销很可能得不偿失。

请使用目标架构相同的 JDK 17 和 Rust 工具链。在 `route-lab` 目录之外创建新项目。这个实验需要在本地运行，不能使用 Playground。

```bash
cargo new --lib --edition 2021 route-native
cd route-native
```

在生成的 `Cargo.toml` 末尾加入以下配置。`cdylib` 是提供给其他语言使用的动态库。

```toml
[lib]
name = "route_native"
crate-type = ["cdylib"]
```

## 从 Java 签名开始

在 `Cargo.toml` 旁新建 `RouteNative.java`。本次练习使用默认包，不重载原生方法。

```java
public final class RouteNative {
    static { System.loadLibrary("route_native"); }

    private static native int classify(int status);

    public static void main(String[] args) {
        for (int code : new int[] {-1, 99, 100, 499, 500, 599, 600}) {
            int expected = code < 100 || code > 599 ? -1 : code / 100;
            int actual = classify(code);
            if (actual != expected) {
                throw new AssertionError(code + " returned " + actual);
            }
        }
        System.out.println("JNI checks passed");
    }
}
```

```bash
javac -h . RouteNative.java
```

打开生成的 `RouteNative.h`，找到 `Java_RouteNative_classify`。Java 方法只声明了一个参数，头文件中却有三个。JVM 会传入当前线程的环境指针。静态方法还会接收类引用，实例方法则接收调用它的对象引用。最后一个参数和返回值的类型都是 `jint`，即有符号 32 位整数。

## 把分类逻辑留在安全的 Rust 里

将 `src/lib.rs` 替换为：

```rust,ignore
use std::ffi::c_void;

fn classify(status: i32) -> i32 {
    match status {
        100..=599 => status / 100,
        _ => -1,
    }
}

// SAFETY: 仅本库导出此 JNI 符号，对应的方法没有重载。
// 签名与 RouteNative.h 一致，不解引用这两个不透明指针。
#[unsafe(no_mangle)]
pub extern "system" fn Java_RouteNative_classify(
    _env: *mut c_void,
    _class: *mut c_void,
    status: i32,
) -> i32 {
    classify(status)
}

#[cfg(test)]
mod tests {
    use super::classify;

    #[test]
    fn rejects_values_outside_the_protocol() {
        assert_eq!(classify(i32::MIN), -1);
        assert_eq!(classify(503), 5);
        assert_eq!(classify(i32::MAX), -1);
    }
}
```

`extern "system"` 采用目标平台的系统调用约定。`#[unsafe(no_mangle)]` 按 JNI 要求保留导出符号的原名。Rust 无法检查该符号是否在所有动态库中唯一，也不能确认签名与 Java 声明一致，需要对照生成的头文件核实。此处只把两个指针当作不透明值接收。**不要解引用这些占位指针**来调用 JNI 函数，需要操作 Java 对象时应使用类型正确的 JNI 绑定。

```bash
cargo test
cargo build --release
java -Djava.library.path=target/release -cp . RouteNative
```

预期输出为 `JNI checks passed`。`System.loadLibrary` 接收逻辑名称，不是平台文件名。比如 macOS 上的文件是 `libroute_native.dylib`，Linux 上则是 `libroute_native.so`。加载失败先检查路径和架构。如果找不到方法，重新生成头文件，逐项对比符号名、包名和参数类型。

## `unsafe` 的权限和责任

`unsafe` 块允许执行解引用裸指针等特定操作，并不会关闭普通 Rust 值的所有权检查。调用者或实现者必须保证编译器无法证明的条件，例如内存对齐、生命周期、内容有效性和访问权限。上面的数字分类逻辑完全不需要 `unsafe` 块。

扩展接口时，还要遵守四条约定：

- JNI 环境属于当前线程，不要把环境指针放进工作队列交给其他线程。
- Java 局部对象引用不是 Rust 拥有的对象。需要跨调用保留对象时，使用相应的 JNI 引用管理接口。
- JNI 的修改版 UTF-8 与 Rust 的 UTF-8 不同，例如空字符的编码就不同。要显式转换，不能强转指针。
- 普通错误应转为约定的返回值或 Java 异常。panic 试图越过不允许栈展开的 ABI 边界可能终止整个进程。Rust panic 并不是 Java 异常。

进一步阅读：[JNI 设计规范](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/design.html)、[JNI 类型](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/types.html)、[Rust 的不安全属性](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-attributes.html)。

## 练习：换一个包名

把类放入 `training` 包并重新生成头文件。Rust 端需要修改什么？动态库名也要改吗？

<details>
<summary>参考答案</summary>

在 Java 文件开头加入 `package training;`，运行 `javac -d . -h . RouteNative.java`。新符号是 `Java_training_RouteNative_classify`。将 Rust 导出函数改成同名，重新构建动态库，再运行 `java -Djava.library.path=target/release -cp . training.RouteNative`。库名仍然是 `route_native`。包名影响符号解析，不影响传给 `loadLibrary` 的名字。

</details>
