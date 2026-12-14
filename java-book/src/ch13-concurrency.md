# 13. 并发编程

## 从两个局部计数开始

用 Java 时，你可能向 `ExecutorService` 提交两个 `Callable<Long>` 任务，再把两次 `Future.get()` 的结果相加。现在输入已经在内存中，两个任务都不需要修改它，正适合用 Rust 的**作用域线程**。

```rust
use std::thread;

fn failures(codes: &[u16]) -> usize {
    codes.iter().copied().filter(|n| (500..=599).contains(n)).count()
}

fn parallel_count(codes: &[u16]) -> usize {
    let (left, right) = codes.split_at(codes.len() / 2);
    thread::scope(|scope| {
        let worker = scope.spawn(|| failures(left));
        let here = failures(right);
        worker.join().expect("counting worker panicked") + here
    })
}

fn main() {
    let codes = vec![503, 200, 500, 404, 502];
    assert_eq!(parallel_count(&codes), 3);
    assert_eq!(parallel_count(&[]), 0);
}
```

```mermaid
flowchart LR
    A[借用状态码切片] --> B[工作线程统计左半段]
    A --> C[当前线程统计右半段]
    B --> D[等待线程结束并求和]
    C --> D
    D --> E[返回总数]
```

`thread::scope` 保证在返回前，作用域内启动的线程都已结束。正是这个保证，让工作线程可以借用局部数据的切片。工作线程可能发生 panic，所以 `join()` 返回 `Result`。如果任务还可能遇到普通的 I/O 错误，它自己也能返回一个 `Result`。线程正常结束和业务操作成功是两回事。

只扫描五个数字时，启动线程的代价通常比扫描更高。服务要处理许多批次时，先测量固定大小线程池的效果，再考虑每批新建一个系统线程。`std::thread::spawn` 不等同于 Java 的执行器。它会启动线程，并要求闭包满足 `Send + 'static`。这里的 `'static` 意味着闭包不依赖短期借用，不要求线程永远运行。

## 用通道转移所有权

```rust
use std::{sync::mpsc, thread};

fn main() {
    let (tx, rx) = mpsc::sync_channel(2);
    let batch = vec![String::from("/a"), String::from("/b")];
    let producer = thread::spawn(move || {
        for route in batch {
            if tx.send(route).is_err() { break; }
        }
    });
    let routes: Vec<_> = rx.into_iter().collect();
    producer.join().unwrap();
    assert_eq!(routes, ["/a", "/b"]);
}
```

`move` 把发送端和向量移入闭包。每次成功发送都会转移一个字符串的所有权。`sync_channel` 是有界通道，缓冲区满时发送方会阻塞。所有发送端都被丢弃且队列中的消息被读完后，接收端的迭代才会结束。如果忘了丢弃一个闲置的发送端副本，接收方可能一直等待。队列已满时，若先等生产者退出再接收，也可能死锁。

## 确实需要共享状态时

Java 的 `synchronized` 保护一段代码。Rust 的 `Mutex<T>` 拥有受保护的 `T`，调用 `lock` 返回一个锁守卫，通过它访问数据。`Arc` 则用线程安全的引用计数让多个所有者共享数据。这两者分工不同。

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let total = Arc::new(Mutex::new(0_u64));
    let mut workers = Vec::new();
    for subtotal in [2, 3, 5] {
        let shared = Arc::clone(&total);
        workers.push(thread::spawn(move || {
            let mut guard = shared.lock().expect("counter lock poisoned");
            *guard += subtotal;
        }));
    }
    for worker in workers { worker.join().unwrap(); }
    assert_eq!(*total.lock().unwrap(), 10);
}
```

`Send` 表示可以在线程间转移所有权。`Sync` 表示可以跨线程共享引用，即 `&T` 满足 `Send`。`Arc` 不会自动让内部数据变得线程安全。例如并发写入时，`Arc<RefCell<T>>` 不能代替 `Arc<Mutex<T>>`。锁中毒（poisoning）提示某个线程可能在持锁期间发生了 panic，是否恢复取决于受保护的数据是否仍然满足约束。

## Rust 有 `CompletableFuture` 吗？

`CompletableFuture.supplyAsync` 会提交任务。调用 Rust 的 `async fn` 则创建一个 Future，执行器轮询它时，函数体才开始运行。`.await` 允许任务在结果尚未就绪时让出执行机会。它不会把阻塞文件操作变成非阻塞操作，也不会自动把计算分摊到多个核心。

```rust
async fn count_batch(codes: &[u16]) -> usize {
    codes.iter().filter(|&&n| n >= 500 && n <= 599).count()
}

fn main() {
    let pending = count_batch(&[503, 200]);
    drop(pending); // 函数体从未执行。
}
```

可以用内层代码块缩短同步锁守卫的作用域，避免持锁跨过 `.await`。关于执行器、取消和异步 I/O，可继续阅读配套的 [Async Rust 教程](../async-book/)。

## 练习：两个线程分别写入

让两个线程分别处理计数数组的一半，给每个元素加一。能否同时省掉 `Arc` 和 `Mutex`？

<details>
<summary>参考答案</summary>

```rust
fn main() {
    let mut counts = [0, 1, 2, 3, 4];
    let (left, right) = counts.split_at_mut(2);
    std::thread::scope(|s| {
        s.spawn(|| { for n in left { *n += 1; } });
        for n in right { *n += 1; }
    });
    assert_eq!(counts, [1, 2, 3, 4, 5]);
}
```

`split_at_mut` 保证两段切片互不重叠，线程作用域保证两份借用都在作用域结束前使用完毕。两个线程不会碰到同一个计数器。

</details>
