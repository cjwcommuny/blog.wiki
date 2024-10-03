[Tokio](https://tokio.rs) 是 Rust 使用最广泛的异步运行时库，这篇 blog 探讨了 Tokio 如何通过 budget 机制均衡任务调度

## Motivation

由于 tokio runtime 是 cooperative async runtime，其任务调度依赖于任务主动 yield back 控制权，不能通过抢占机制（preemption）来实现任务均衡调度。如果某个任务一直被执行（比如在某个 tight loop 中一直在 read from source，且 source 总是 ready），那么会导致这个任务一直不把控制权交还给 scheduler，这可能会导致其他任务 starving。为了解决这个问题 tokio 引入了 budget 机制，通过为任务设定一个 budget，防止某个任务无限消耗时间片

## TLDR

为每个任务设定一个 budget，当这个任务成功从一个 await point 达到下一个 await point 时，budget 会减少，当 budget 减到零时，任务必须将控制权返还给 runtime

## 解释

对应的数据结构 `runtime::coop::Budget`:

```rust
struct Budget(Option<u8>);
```

Budget 通过 `thread_local` 变量 `CONTEXT.budget` 设置。之所以使用 `thread_local` 应该是因为 Rust 的 `std::task::Context` 没有地方可以存放 budget。如果后续官方实现 context 的自定义字段，budget 可能会被移到 context 中。

通过函数 `with_budget` 形成一个 scope，化简后的 `with_budget` 实现为：

```rust
fn with_budget<R>(budget: Budget, f: impl FnOnce() -> R) -> R {
	let prev_budget = CONTEXT.budget.get();
	CONTEXT.budget.set(budget);

    f()

    CONTEXT.budget.set(prev);
}
```

函数 `f` 内部可以通过 `CONTEXT.budget` 来判断是否继续执行。

可以为 task 的每次执行设定 budget，每次 poll 都会把 budget 减一，当 budget 到 0 时，无法继续被 poll，必须返回 `Poll::Pending`，并将控制权返回给 scheduler。

一个典型的（化简的）使用方式是：

```rust
fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
	// 尝试扣除 budget，如果没有 budget 则直接返回 Pending
    let prev_budget = match poll_proceed(cx) {
        Poll::Ready(prev_budget) => prev_budget,
        Poll::Pending => return Poll::Pending,
    };

    let ret: Poll<Self::Output> = Pin::new(&mut self.inner).poll(cx);

    // 如果没有成功 made progress，需要返回之前被扣除的 budget，
    if !ret.is_ready() {
        CONTEXT.budget.set(prev_budget);
    }

    ret
}

pub(crate) fn poll_proceed(cx: &mut Context<'_>) -> Poll<Budget> {
    let mut budget = CONTEXT.budget.get();
    let decrement = budget.decrement();
    if decrement.success {
        let prev_budget = CONTEXT.budget.get();
        CONTEXT.budget.set(budget);

        Poll::Ready(prev_budget)
    } else {
        // 这个 future 需要被 poll，但是没有 budget 了
        // 所以调用对应的 waker，让 executor 能下次再次调度到它
        cx.waker().wake_by_ref();
        Poll::Pending
    }
}
```

## 相关讨论

- [https://tokio.rs/blog/2020-04-preemption](https://tokio.rs/blog/2020-04-preemption)
- [https://internals.rust-lang.org/t/runtime-agnostic-cooperative-task-scheduling-budget/18796](https://internals.rust-lang.org/t/runtime-agnostic-cooperative-task-scheduling-budget/18796)
