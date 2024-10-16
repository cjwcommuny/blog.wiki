## 没有 HKT（Higher-kinded Types）

没有 HKT 是在 Rust 实现 [`Functor`](https://wiki.haskell.org/Functor) 的第一个难点，但是可以使用 Rust 1.65 引入的 GAT 特性来绕过，比如可以这样写：

```rust
trait Functor {
    type Wrapper<B>;
    type Unwrapped;

    fn fmap<U, F>(self, f: F) -> Self::Wrapper<U>
    where
        F: Fn(Self::Unwrapped) -> U;
}
```

## Conflicting trait implementations

考虑如下对 `Option` 和 `T: Iterator` 的实现：

```rust
impl<T> Functor for Option<T> {
    type Wrapper<B> = Option<B>;
    type Unwrapped = T;

    fn fmap<U, F>(self, f: F) -> Self::Wrapper<U>
    where
        F: Fn(Self::Unwrapped) -> U,
    {
        self.map(f)
    }
}

impl<T> Functor for T where T: Iterator {
    type Wrapper<B> = T;
    type Unwrapped = T::Item;

    fn fmap<U, F>(self, f: F) -> Self::Wrapper<U> where F: Fn(Self::Unwrapped) -> U {
        self.map(f)
    }
}
```

Rust 编译器会给出错误：

```
error[E0119]: conflicting implementations of trait `Functor` for type `Option<_>`
  --> src/lib.rs:36:1
   |
12 | impl<T> Functor for Option<T> {
   | ----------------------------- first implementation here
...
36 | impl<T> Functor for T where T: Iterator {
   | ^^^^^^^^^^^^^^^^^^^^^ conflicting implementation for `Option<_>`
   |
   = note: upstream crates may add a new impl of trait `std::iter::Iterator` for type `std::option::Option<_>` in future versions
```

因为在将来，`Option<T>` 可能会被实现了 `Iterator` trait，所以两个实现可能冲突。这极大增加了实现 `Functor` 实现的麻烦程度，并且也限制了其应用。

## `FnOnce` vs. `FnMut` vs `Fn`

`Option<T>::map` 的函数签名是：

```rust
pub fn map<U, F>(self, f: F) -> Option<U>
where
    F: FnOnce(T) -> U,
```

而 `Iterator::map` 的函数签名是：

```rust
fn map<B, F>(self, f: F) -> Map<Self, F> ⓘ
where
    Self: Sized,
    F: FnMut(Self::Item) -> B,
```

可以发现两者的 `F` 这一参数实现的 trait 是不同的，一个是 `FnOnce`，另一个是 `FnOnce`。这样一来，该如何设计 `Functor::fmap<U, F>` 中的 `F` 的 trait bound 呢？如果直接设计为 `Fn`，那么相当于缩小了 `F` 的范围，但这样是否合理呢？

一种解决思路是定义多个 `Functor` trait，比如 `FunctorOnce`，`FunctorMut` 和 `Functor`。但是这又会带来新的问题：

首先，对于 `rayon::ParallelIterator` 我们没办法用这三个 trait 来为其自动实现 functor，因为它的 map 方法接受的函数的签名为：

```rust
F: Fn(Self::Item) -> R + Sync + Send,
R: Send
```

这意味着我们还需要增加新的 trait，而我们永远无法事先实现所有 trait。

其次，`FunctorOnce`，`FunctorMut` 和 `Functor` 这三个 trait 实际上存在某种 hierarchy，所以最好能实现某种自动转换。但是一旦你想要实现自动转换，就肯定会遇到 Conflicting trait implementations 这个 error。

## Return type of `fmap`

考虑对 `T: Iterator` 实现 `Functor`：

```rust
impl<T> Functor for T where T: Iterator {
    type Wrapper<B> = T;
    type Unwrapped = T::Item;

    fn fmap<U, F>(self, f: F) -> Self::Wrapper<U> where F: Fn(Self::Unwrapped) -> U {
        self.map(f)
    }
}
```

这里编译器会报错：

```
error[E0308]: mismatched types
  --> src/lib.rs:41:9
   |
36 | impl<T> Functor for T where T: Iterator {
   |      - this type parameter
...
40 |     fn fmap<U, F>(self, f: F) -> Self::Wrapper<U> where F: Fn(Self::Unwrapped) -> U {
   |                                  ---------------- expected `T` because of return type
41 |         self.map(f)
   |         ^^^^^^^^^^^ expected type parameter `T`, found struct `Map`
   |
   = note: expected type parameter `T`
                      found struct `Map<T, F>`
```

这是因为 `self.map(f)` 返回的类型是 `Map<T, F>` 而不是 `Self::Wrapped<U>`。Functor 的数学定义要求 `fmap` 的返回值必须拥有同一个 type constructor，这里并不能满足，因为 Rust 中不是所有变量都是分配在堆上的。
