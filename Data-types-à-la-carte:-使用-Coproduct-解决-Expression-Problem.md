## 问题背景

编程语言领域有一个著名的问题叫做 expression problem，定义如下：

> The goal is to define a data type by cases, where one can add new cases to the data type and new functions over the data type, without recompiling existing code, and while retaining static type safety.

简单来说就是，我们希望定义一个 tagged union 的数据结构，并且能向这个数据结构加入新的 case 或函数而不需要重新编译原代码。

Data types à la carte 这一技巧正是用于解决 expression problem 的一个方法。

考虑如下的典型问题：

```haskell
data Expr = Lit Int | Add Expr Expr

eval :: Expr -> Int
eval (Lit x) = x
eval (Add x y) = eval x + eval y
```

我们有 `Expr` 这个数据结构，它包含 `Val` 和 `Add` 两个 variants，通过 sum type 联系在一起。我们有一个函数 `eval` 去计算一个表达式的值。如果我们需要添加一个新的函数 `render` 将一个表达式转换为字符串，我们不需要修改原先代码，从而很容易满足 expression problem 的目标：

```haskell
render :: Expr -> String
render (Lit x) = show x 
render (Add x y) = "(" ++ render x ++ " + " ++ render y ++ ")"
```

但是一旦需要我们添加一个新的 case `Mult` 作为乘法表达式，我们就需要修改原先的 `Expr` 这个数据结构为：

```haskell
data Expr = Lit Int | Add Expr Expr | Mult Expr Expr
```

因此需要重新编译原代码，从而不满足 expression problem 的目标。

## 解决方案

### 铺垫

本节使用 pipe operator：

```haskell
x |> f = f x
```

首先引入 `Fix` 这一不动点类型：

```haskell
data Fix :: (* -> *) -> * where
	In :: (f (Fix f)) -> Fix f
```

之所以叫做不动点是因为其定义 `Fix f = f (Fix f)` 即为不动点的定义（定义域为 `* -> *`）。`Fix` 相当于是一个递归定义的 `List`，这里使用 `Fix` 来方便定义表达式计算中的树递归结构。

对于这个不动点结构，我们有类似于 `List` 上的 `fold` 函数：

```haskell
foldFix :: Functor f => (f a -> a) -> Fix f -> a
foldFix f (In e) = e |> fmap (foldFix f) |> f
```

这一 `fold` 函数能将 `Fix` 结构折叠为单一的 `a`.

接着引入 coproduct operator `:+:`，coproduct 与 `Either` 很像，只不过 coproduct `f :+: g` 是定义在 `* -> *` 上的，而 `Either a b` 的 type parameters 则是 `*`。同时由于 `Either` 这一结构与 subtyping 系统中的 union type 对应，coproduct 相当于 union type constructor。

```haskell
-- Coproduct
infixr 1 :+:
data ((f :: * -> *) :+: (g :: * -> *)) (e :: *) = Inl (f e) | Inr (g e)
```

`Inl` 和 `Inr` 是左右两个 constructor。我们可以为 coproduct 定义 functor：

```haskell
instance (Functor f, Functor g) => Functor (f :+: g) where
  fmap f (Inl a) = Inl (fmap f a)
  fmap f (Inr b) = Inr (fmap f b)
```

接着引入 subsume operator `:<:`：

```haskell
class (Functor sub, Functor sup) => sub :<: sup where
  inj :: sub a -> sup a
```

`sub :<: sup` 相当于是在说 `sub` 是 `sup` 的 sub-type-constructor，这对应于 subtyping 关系。

subsume operator 有且仅有三条 rules，这三条规则相当于定义了什么样的类型才算 sub-type-constructor。`f :<: g1 :+: g2 :+: ... :+: gn` 等价于存在一个 `gi ~ f`。

```haskell
instance Functor f => f :<: f where
  inj = id

instance (Functor f, Functor g) =>  f :<: (f :+: g) where
  inj = Inl

instance (Functor f, Functor g, Functor h, f :<: g) => f :<: (h :+: g) where
  inj = Inr . inj
```

由于 Haskell 类型系统本身不支持 backtracking，所以使用 typeclass 来实现 subsume operator 其实并不完美，应该使用 type family 来实现。以上的实现会带来 overlapping 的问题，同时不能支持所有可能的情况，但是作为教学使用比较简洁。

将不动点 `Fix` 和 subsume operator 结合，可以自动将 `Fix` 中不同 type constructor 的部分替换为 super type constructor：

```haskell
inject :: (g :<: f) => g (Fix f) -> Fix f
inject = In . inj
```

从铺垫可以猜到，解决 expression problem 的基本思路是，使用 Haskell 的类型系统模拟一个 “sub-type-constructor” 的系统（类似于 subtyping）。

### 实例

我们通过解决开头提出的表达式计算的典型问题，来看看怎么应用 Data types à la carte 这一 pattern：

首先定义如下结构：

```haskell
data Lit a = Lit Int deriving Functor -- a is a phantom type
data Add a = Add a a deriving Functor
```

对于每一个函数，我们都定义一个 typeclass，比如 `eval` 函数：

```haskell
class Functor f => Eval f where
  evalAlgebra :: f Int -> Int
```

同时为所有 case 实现这一函数：

```haskell
instance Eval Lit where
  evalAlgebra (Lit x) = x

instance Eval Add where
  evalAlgebra (Add x y) = x + y
```

接着为 coproduct 实现这一函数，用以描述当出现 sub-type-constructor 结构的时候，如何派发函数：

```haskell
instance (Eval f, Eval g) => Eval (f :+: g) where
  evalAlgebra (Inl l) = evalAlgebra l
  evalAlgebra (Inr r) = evalAlgebra r
```

对于一个一般的不动点 `Fix`，我们也可以实现 `Eval`:

```haskell
eval :: Eval f => Fix f -> Int
eval fix = fix |> foldFix evalAlgebra
```

添加 `Add` 和 `Lit` 的 smart constructor：

```haskell
lit :: (Lit :<: f) => Int -> Fix f
lit = inject . Lit

add :: (Add :<: f) => Expr f -> Expr f -> Fix f
add e1 e2 = Add e1 e2 |> inject
```

这样一来，一个加法表达式可以表示为：

```haskell
expr :: Fix (Add :+: Lit)
expr = add (lit 5) (lit 6)
```

### 扩展实例

#### 添加 `Mult`

```haskell
data Mult a = Mult a a deriving Functor

instance Eval Mult where
  evalAlgebra (Mult x y) = x * y

mult :: (Mult :<: f) => Fix f -> Fix f -> Fix f
mult e1 e2 = Mult e1 e2 |> inject
```

这时，可以写加法乘法混合表达式：

```haskell
expr2 :: Fix (Mult :+: Add :+: Lit)
expr2 = mult (add (lit 5) (lit 6)) (lit 2)
```

#### 添加新函数 `pretty`

```haskell
class Functor f => Pretty f where
  prettyAlgebra :: f String -> String

pretty :: Pretty f => Expr f -> String
pretty (In x) = x |> fmap pretty |> prettyAlgebra

instance Pretty Lit where
  prettyAlgebra (Lit x) = show x

instance Pretty Add where
  prettyAlgebra (Add x y) = "(" ++ x ++ "+" ++ y ++ ")"

instance Pretty Mult where
  prettyAlgebra (Mult x y) = "(" ++ x ++ "*" ++ y ++ ")"

instance (Pretty f, Pretty g) => Pretty (f :+: g) where
  prettyAlgebra (Inl f) = prettyAlgebra f
  prettyAlgebra (Inr f) = prettyAlgebra f
```

能打印出表达式：

```haskell
> pretty expr2
"((5+6)*2)"
```

## 参考资料

- 原论文：Swierstra, Wouter. "Data types à la carte." Journal of functional programming 18.4 (2008): 423-436.
- 使用 type family 实现的论文：Bahr, Patrick. "Composing and decomposing data types: a closed type families implementation of data types à la carte." Proceedings of the 10th ACM SIGPLAN workshop on Generic programming. 2014.
- Codewars 练习题： [https://www.codewars.com/kata/54808fc8ab03a23e82000a1f/train/haskell](https://www.codewars.com/kata/54808fc8ab03a23e82000a1f/train/haskell)
- Idris 的实现：[https://github.com/pa-ba/alacarte-idris](https://github.com/pa-ba/alacarte-idris)
