在一个 message-passing 分布式系统中，可以定义 event 的概念，比如 message 的发送/接受就是典型的 event。在没有一个全局的时钟的假设下，存在一些 event 我们无法比较它们出现的先后顺序。

比如两个完全孤立，没有相互交流的节点，我们事实上无法比较它们上面各自出现的 event，因为没有全局的 clock，两个节点上自己的 clock 不一定是同步的。

这一情形很像物理学中相对论的描述，时间本身和空间相关联，光的传播类似于 message passing，两个节点只有通过 message 交流后才能比较相对的时间关系。

为了捕捉 event 之间的这种 partial order 关系，可以如下定义 happens-before 关系：

<img src="https://github.com/user-attachments/assets/9febb44e-7e9b-48ba-b054-58e07c4eb2d3" width="500"/>

当 event `a` 和 `b` 既不满足 `a -> b` 也不满足 `b -> a` 时，称 `a` 和 `b` 是 concurrent 的（`a || b`）.

可以发现在不同节点上的时钟，只有当两个 message 存在关联，才能出现可比较的关系

## Lamport clock

Lamport clock 是部分描述 happens-before 关系的一种尝试，定义如下：

<img src="https://github.com/user-attachments/assets/1f2477b2-b5b5-482c-bf56-6b4244995399" width="500"/>

<img src="https://github.com/user-attachments/assets/8b7763b0-f468-4277-8883-3270f4fa48e2" width="500"/>


基本思路是每个节点维护自己的 local clock，每当 event 出现时（比如 send/receive message）更新自己的 local clock 至最新。

Lamport clock 为 event 集合带来了一个 total order 关系，方便 event 之间进行排序，但是由于 happens-before 本身是 partial order，所以 Lamport clock 显然无法完全描述 happens-before 关系。

## Vector clock

vector clock 是为了方便比较 Happens-before 关系而生的，vector clock 之间的 partial order 关系被设计为等价于 Happens-before 之间的 partial order。

vector clock 的定义如下：

<img src="https://github.com/user-attachments/assets/bc328440-2f1f-4647-b2d9-2c212b930503" width="500"/>

<img src="https://github.com/user-attachments/assets/c2568751-8f89-44ca-86ad-6c72117265ad" width="500"/>


注意，对于 send event `s` 来说，`s.vector_timestamp` 是发送前 increment self clock component 之后的 vector timestamp；对于 receive event `s` 来说，`s.vector_timestamp` 是接受到消息后，做 pairwise-max 并且 increment self clock component 之后的 vector timestamp。

可以证明命题：

Event `a -> b` 当且仅当 `a.vector_timestamp < b.vector_timestamp`

证明思路大致如下：

正方向：当 `a` 是 send，`b` 是同一 message 的 receive 时，由于 pairwise-max 操作加上 increment self clock component 操作，`b.vector_timestamp` 总是大于 `a.vector_timestamp`，对于其他 `a -> b` 的情况要么是 trivial 的，要么可以通过传递性得知

反方向：用反证法，只需要证明 `a || b` 和 `a.vector_timestamp < b.vector_timestamp` 矛盾。当 `a || b` 时，`a.vector_timestamp[a.process] >= b.vector_timestamp[a.process]`。


