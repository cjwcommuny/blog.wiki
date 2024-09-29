本文是以下论文的阅读笔记：

```
Noonan, Matt. "Ghosts of departed proofs (functional pearl)." Proceedings of the 11th ACM SIGPLAN International Symposium on Haskell. 2018.
```

复现代码：[https://github.com/cjwcommuny/gdp](https://github.com/cjwcommuny/gdp)


## 场景：sortBy & mergeBy

考虑你需要实现 `sortBy` 和 `mergeBy` 两个函数，分别用于对 list 进行排序，以及对两个已排序的 list 进行合并：

```haskell
sortBy :: forall a. (a -> a -> Ordering) -> [a] -> [a]
mergeBy :: forall a. (a -> a -> Ordering) -> [a] -> [a] -> [a]
```

要想让 `mergeBy` 函数得到预期的效果，我们需要保证传入的两个 list（类型为 `[a]`）满足两个条件：

- 第一个条件是这两个 list 应该是已经通过 `sortBy` 函数排好序的；

- 第二个条件是这两个 list 在使用 `sortBy` 排序时使用了同一个 comparator（类型为 `a -> a -> Ordering`）。

**核心需求**：想要在运行时保证这两个条件需要引入额外的运行开销，我们希望能在编译时期对这两个条件进行检查。

## GDP 技巧

Ghosts of departed proofs (gdp) 是一种用于 precondition 检验的 type-level 的技巧。gdp 利用了 Rank-2 type 能隐藏 existential type 的特点，来实现无运行开销的 precondition 检验。在 `sortBy & mergeBy` 这个例子中，我们可以使用 gdp 来保证 `mergeBy` 的输入满足正确运行的两个条件。当然如果语言本身支持 dependent type 就没那么多问题了…

我们首先使用 newtype 模式和 phantom type 来构造一个 `Named` 结构：

```haskell
newtype Named name a = Named a

name :: forall a t. a -> (forall name. Named name a -> t) -> t
name x k = k (coerce x)
```

从 `forall` 的位置可以看出来，`name` 函数中的叫做 `name` 的 type parameter 是 existential type。

可以通过 `coerce` 函数（来自 `Data.Coerce`）想要将一个 inner type 转换为 `newtype` 的 wrapper type；为了将 `newtype` 的 wrapper type 转换为 inner type，可以定义如下 typeclass:

```haskell
class The d a | d -> a where
    the :: d -> a
    default the :: Coercible d a => d -> a
    the = coerce
```

并且为 `Named` 实现这一 typeclass:

```haskell
instance The (Named name a) a
```

gdp 这一技巧和 `STMonad` 的操作异曲同工，类似地还启发了 Rust 的 `GhostCell`.

## 解决 sortBy & mergeBy 场景

首先我们需要一个结构 `SortedBy` 来表示一个 `list :: a` 已经使用了 `comparator` 排好序了：

```haskell
newtype SortedBy comparator a = SortedBy a
```

并且为 `SortedBy` 实现 `The` typeclass：

```haskell
instance The (SortedBy comparator a) a
```

`sortBy` 和 `mergeBy` 可以写为：

```haskell
sortBy :: forall comparator a. Named comparator (a -> a -> Ordering) -> [a] -> SortedBy comparator [a]
sortBy comparator xs = coerce (L.sortBy (the comparator) xs)

mergeBy :: forall comparator a. Named comparator (a -> a -> Ordering) 
  -> SortedBy comparator [a]
  -> SortedBy comparator [a]
  -> SortedBy comparator [a]
mergeBy comparator xs ys = coerce (U.mergeBy (the comparator) (the xs) (the ys))
```

注意我们**避免**将 `SortedBy` 的 data constructor 暴露出去，因此用户要获得一个 `SortedBy` 结构必须通过 `sortBy` 或 `mergeBy`。同理，由于 `Named` data constructor 不会被暴露给用户，要构造一个 `Named comparator a` 必须使用 `name` 函数。

用法：

```haskell
list1 :: [Integer]
list1 = [1, 3, 5]

list2 :: [Integer]
list2 = [0, 2, 4]

sortAndMerge :: [Integer]
sortAndMerge = merged
  where merged = name (comparing Down) $ \comp ->
          let list1' = sortBy comp list1
              list2' = sortBy comp list2
          in  the (mergeBy comp list1' list2')
```

`comparing Down :: a -> a -> Ordering` 是 comparator。
