# TLDR

[Linearizable](https://en.wikipedia.org/wiki/Linearizability) 和 [Serializable](https://en.wikipedia.org/wiki/Database_transaction_schedule) 的主要区别在于是否保持 global time order 不变

# 解释

分布式系统中有两个 order，一个是 global order，即全局的 message 时间顺序，适用于所有节点；一个是 local order，是单节点内的 message 时间顺序。

对于 Serializable 来说，serialize 之后相同节点 message 的顺序不变即可（即 local order 不变），不同节点之间 message 的相对顺序可能被打乱了；但是对于 Linearizable 来说，linearize 之后不仅相同节点的 message 之间相对顺序要不变（保持 local order），所有 message 的想对顺序都要保持不变（即 global order）。所以 Linearizable 比 Serializable 更强。

由于 Linearizable 保证了 global order 不变，所以能保证 read-after-write 总是读到最新值，即使这个值是其他节点写入的。

# 脑洞一下……

由于 Linearizable 要求存在一个全局的时间，这意味着 Linearizable 实际上对应了牛顿经典时空观，而不是相对论时空观……以后人类如果部署不同节点在遥远的不同星球上，或者部署在近光速飞行的宇宙飞船上时（此时需要考虑相对论效应），应该就完全没法保证 Linearizable 了……
