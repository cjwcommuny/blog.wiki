这篇是 [Fault‐tolerant Message‐passing distributed System](https://link.springer.com/book/10.1007/978-3-319-94141-7) 这本书的阅读笔记……

# Notation & Assumptions

- process: 相当于一个 actor
- the set of processes is static: $n$ processes.
- $t$: upper bound on the number of processes that can be faulty
- Each channel is 
	- bidirectional (it can carry messages in both directions)
	- have an infinite capacity (it can contain any number of messages, each of any size).
- failures 分为两种
	- crash failures: processes can crash
		- 对于 crash 后 restart 的情况，可以通过 persist 合适的 state，把这种情况当作 process pause （async 的一种特例）来处理
	- Byzantine failures: 包含 crash failures, not follow the behavior assigned to it by the local algorithm.
- fair communication channel: message 在传递时会被 discarded
- processing times are negligible with respect to message transfer delays
- async system: communication 的时间没有 bound

# Broadcast

broadcast protocol 处于应用层和具体的传输层之间

## Operations
![355BDAC1-2131-4A88-8840-508A7AE6F942 05543920a0864e38aed54860bccc5a96](https://github.com/user-attachments/assets/30bd373e-0c07-49e8-b633-1e5b6a6f1fc6)

- `broadcast(m)`: 向所有 process 广播信息 m
- `deliver(m)`: 把已经接收到的广播信息 m 发送给 application

## Assumptions

- async message: message 可能会乱序，且达到时间没有 time bound
- message processing is atomic: 可以使用 channel 来单线程处理

## Definition

### Common Requirements

- **validity**: if `m` is delivered by a process, `m` has been previously broadcasted by the process `m.sender`
- **integrity**: a process deliver a message at most once

### Best-effort Broadcast

除了 validity 和 integrity 之外的需要满足的条件：

- **termination-1**: if non-faulty process broadcast a message, each non-faulty process delivers it

### Regular Reliable Broadcast

除了 validity, integrity 和 termination-1 之外的需要满足的条件：

- If a **non-faulty** process delivers a message, then each non-faulty process delivers the message

### Uniform Reliable Broadcast

除了 validity, integrity 和 termination-1 之外的需要满足的条件：

- **termination-2**: If a process **(no matter faulty or not)** delivers a message, then each non-faulty process delivers the message

#### Properties

- the non-faulty processes deliver the same set of messages
- this set includes all the messages broadcast by the non-faulty processes
- each faulty process delivers a subset of the messages delivered by the non-faulty processes.

### Note

- termination-1 意味着 non-faulty process 只要 broadcast message，所有 non-faulty process 一定能收到 message
- termination-2 意味着只要有一个 process deliver 了 message，即使这个 process 之后 faulty 了，其他 non-faulty process 一定也能 deliver 这个 message
- 之所以叫做 uniform 是因为 termination-2 中不论 deliver 的 process 是否 faulty，都会保证其他 non-faulty process 一定 deliver
- 这里的 non-faulty 是指 process 一直正常

# Broadcast under $CAMP_{n, t}(\Phi)$

## Assumptions

- $$CAMP_{n, t}(\Phi)$$
	- process can have crash failures
		- process 一旦 crash 不会恢复
	- async timing model
	- processing times are negligible with respect to message transfer delays
	- the communication channel is fully connected
		- process 之间 links 的拓扑图结构是 fully connected 的
	- the communication channel is reliable
		- neither creates, nor duplicates, nor loses messages

## Algorithm for URB

此时满足 perfect communication channel，message 不会丢失。因此只需要收到 message 后将 message 转发给其他节点（除了原始的 sender 和自己外），转发后再 deliver

![F17DF188-4D23-448D-98E0-C7307D3E9320 42aca8408d90495f977542dcdda16d75](https://github.com/user-attachments/assets/92749b70-a594-41d8-906d-a82268c78824)


message 重复问题可以使用 `(process_id, local_sequence_number)` 丢弃处理过的消息

## FIFO (First In, First Out) URB

### 定义

除了 validity, integrity, termination-1 和 termination-2 之外的需要满足的条件：

- FIFO message delivery: if a process broadcast a message $m$ and later broadcast $m'$, no process delivers $m'$ before delivers $m$.

### Note

- fifo-broadcast by each process (taken separately) are delivered according to their sending order. 
- There is no delivery constraint placed on messages broadcast by different processes.

### Algorithm

<img width="626" alt="CleanShot 2023-11-10 at 12 41 24@2x f648194eed2945af983902331a7048cb" src="https://github.com/user-attachments/assets/3682a1fd-8c0e-4bee-8c66-8a17b7140053">


FIFO middleware 维护了两个变量：

- $msg\_set_i$: initialized to $\Phi$, used to keep the messages that have been URB-delivered but not yet FIFO-delivered by process $i$.
- $next_i[j]$: initialized to $[1, ..., 1]$, the sequence number of the next message that process $i$ will fifo-deliver from  process $j$.

<img width="929" alt="CleanShot 2023-11-10 at 12 53 23@2x 84b38fcd3ada43e682f47450117dfb68" src="https://github.com/user-attachments/assets/fbe956d2-a20b-4e77-a06e-4f241529f62e">


#### Note

- FIFO middleware 基于 URB middleware
- FIFO middleware 只 deliver sequence number 等于当前维护的 $next_i[j]$ 的 message. 对于提前到达的 message 进行 buffer

## CO (Causal Order) Message Delivery

### Causal Order

定义 message set $M$ 上的 partial order $\rightarrow_M$:

For any $m, m' \in M$, $m \rightarrow_M m'$ iff

- $m$ and $m'$ are CO-broadcast by the same process and $m$is CO-broadcast before $m'$ (**FIFO order**), or
- $m$ has been CO-delivered by a process $i$ before $i$ CO-broadcasts $m'$(**local order**), or
- There is message $m'' \in M$ such that $m \rightarrow_m m''$ and $m'' \rightarrow_M m'$. (传递性)

### Causal Order Property

If $m \rightarrow_M m'$, no process CO-delivers $m'$ unless it has previously CO-delivered $m$.

### local order

- **local order property**: If a process delivers a message $m$ before broadcasting a message $m'$, no process delivers $m'$ unless it has previously delivered $m$.

**Theorem**: Causal order property is equivalent to the combination of FIFO order property and local order property.

### 基于 URB 构造 CO broadcast

#### 算法

![5681FF84-C67F-4D8F-BAF4-AD2B731E586F 2f33e183f16148acaac03978d0a0ee0d](https://github.com/user-attachments/assets/b7c76799-5991-4dd7-a2fd-004042793588)



这里定义了 vector 的偏序关系,
其中 $DC_i(m) = casual\_past_i \ge m.casual\_past$

#### Note

- $done_i$的作用是用于同步，要求在 broadcast 下一个 message 前，需要 deliver 自己 broadcast 的上一个 message，并更新 `causal_past`.
- `msg_set` 用于 buffer 还未 CO-deliver 的 message
- 重要的 property:
	$$m \rightarrow_M m' \Rightarrow m.casual\_past < m'.casual_past$$
	- 相当于把 casual order 通过 vector 表示

## Total order broadcast

- It is impossible to construct a total order broadcast abstraction in $CAMP_{n, t}(\Phi)$. 
- The total order broadcast impossibility is due to the net effect of asynchrony and process crashes even in a system model in which no message is lost.

# Broadcast under $CAMP_{n, t}(-FC， t < \frac{n}{2})$

## Assumption

- $CAMP_{n, t}(\Phi)$, weakened by $-FC$ (the fair channel assumption).
- there is a majority of processes which never crash

### Fair channel assumption

- validity: If $p_j$ receives a message from $p_i$, this message has been previously sent by $p_i$ to $p_j$.
- integrity: For any message msg, if $p_j$ receives msg from $p_i$ an infinite number of times, then $p_i$ has sent msg to $p_j$ an infinite number of times.
- termination: For any message msg, if $p_i$ sends msg an infinite number of times to $p_j$, and $p_j$ executes “receive () from $p_i$” infinitely often, it receives msg from $p_i$ an infinite number of times.

#### Note

- termination properties 的 implication
	- each message msg that is sent infinitely often cannot be lost
	- if a message msg is sent an arbitrary but finite number of times, there is no guarantee on its reception.
	- 同一个 message 被 send infinitely


## URB under$CAMP_{n, t}(-FC， t < \frac{n}{2})$

在 $CAMP_{n, t}(-FC， t < \frac{n}{2})$条件下构造 URB：

<img width="832" alt="截屏2023-11-16 22 38 58 613a003a86414713bc872dc3b155db64" src="https://github.com/user-attachments/assets/b7109745-4726-4368-9a8f-e77a4f551dbb">

注意：
- `Diffuse` 这个函数不会 terminate，会永远循环下去，可以通过引入 acknowledgement 来提前终止部分，但是不能保证所有的 `Diffuse` 都会 termination，因为可能出现对方 crash 的情况
- `Diffuse` 收到一条消息后转发，当一个 process $p_i$ URB-deliver 一个 message 时，必定存在一个 non-faulty process received 了这个 message，这个 non-faulty process 后续会通过 `Diffuse` 转发这个 message，因此即使 $p_i$在 URB-deliver 后 crash 了，所有的 non-faulty process 都能收到这个 message
- $rec\_by_i[m]$的类型是 `Set<Id<Process>>`
- 由于至少有 $t+1$个 process 是 non-faulty 的，所以$|rec\_by_i[m]|\ge t + 1$eventually 会发生

### Impossibility

在 $CAMP_{n, t}(-FC， t \ge \frac{n}{2})$的情况下不可能构造 URB。

直观的原因是，fair channel 的性质表明如果一个 process 要 receive message，sender 必须是 non-faulty 的，只有这样才能 send infinitely 来保证 receiver 最终收到。

如果要满足 termination-2 (uniformity)，当任意一个 process URB-deliver 了 message 时，必须存在至少一个 non-faulty process（包括 message 的 owner）已经 receive 了 message。

假设 $t$有上界 $n'$ 满足 $t \le n'$, 要满足 termination-2, process 在 URB-deliver 前需要确认有 $n' + 1$ 个 process receive 了 message，由于 $t$ 超过了半数，这并不总是能做到的

注意 $CAMP_{n, t}(-FC， t \ge \frac{n}{2})$ 情况下，regular reliable broadcast 可以做到


# URB in $CAMP_{n,t}(-FC)$ with Failure detectors


## Theorem

在 $CAMP_{n,t}(-FC)$ 条件下为了实现 URB 所需要知道的最少的关于 failure 的信息是 failure detectors class $\Theta$.

## Failure detectors class $\Theta$

- **Accuracy**. $\forall i \in \Pi: \forall \tau \in T: (trusted_i^\tau \bigcap correct(F)) \ne \phi$
- **Liveness**. $\exist \tau \in T: \forall \tau' \ge \tau: \forall i \in correct(F): trusted_i^{\tau'} \subseteq correct(F)$

### 标记

- 其中 $\Pi$ 是所有 process identity 的集合；
- $trusted_i^\tau$ 是在 $\tau$ 时刻 process $i$ 上的 failure detector 认为的当前还未 faulty 的 process identity 的集合；
- $correct(F)$ 是所有 non-faulty process identity 的集合

### 解释

- accuracy: any set $trusted_i$ contains at least one non-faulty process, which is not required to always be the same
- liveness: after some time, the set $trusted_i$ contains only non-faulty processes.

## Algorithm

![截屏2023-11-16 22 38 58 613a003a86414713bc872dc3b155db64](https://github.com/user-attachments/assets/614c1d8c-7aa0-4ac6-9854-f5d107c7b166)


和 $CAMP_{n, t}(-FC， t < \frac{n}{2})$ 的算法类似，只是 URB-deliver 的条件改为：

$$(trusted_i \subseteq rec\_by_i[m]) \wedge (p_i \text{ has not yet URB-delived } m)$$

- Accuracy 保证了 $rec\_by_i[m]$ 中必定包含了至少一个 non-faulty process
- Liveness 保证了最终 $trusted_i \subseteq rec\_by_i[m]$条件总会达到，因为 $trusted_i$ 中最终只会包含 non-faulty process，这些 process 总会 receive message

## Building $\Theta$ in$CAMP_{n, t}(-FC， t < \frac{n}{2})$

<img width="797" alt="截屏2023-11-19 21 31 03 525ef97519dd431d9e9b8b4e540b457b" src="https://github.com/user-attachments/assets/a39f6d41-3b8e-4e99-bd24-6e9a48bdf79f">


- 总是把 $trusted_i$设置为前 $\lceil \frac{n+1}{2} \rceil$保证了 accuracy
- 用 health check 获取最新的 non-faulty process 信息，最终 queue 的前 $\lceil \frac{n+1}{2} \rceil$ 必定全是 non-faulty 的 process

# Quiescent URB with failure detectors

## Quiescence property

- 定义：if each application message it has to transfer to its destination processes gives rise to a finite number of protocol messages.
- 构造 quiescent URB 的核心思想是使用 failure detector 判断 peer 是否 crash，使用 ACK 来判断 receiver 是否收到消息

## Termination property

对于某个消息 $m$, 发送的函数不会永久运行

## `P`: perfect failure detectors

### Property

![](2023-11-22%2012:10%20Microsoft%20Lens.jpeg)

- completeness: $\exist \tau \in T: \forall \tau' \ge \tau: \forall i \in correct(F): \forall j \in faulty(F): j \in suspected_i^{\tau'}$
- strong accuracy: $\forall \tau \in T: \forall i,j\in alive(\tau'): j \notin suspected_i^{\tau'}$

#### Note

- 对于 `P` failure detector 来说，failure 不再是困难，系统只需要处理 async 这一个困难即可

### 通过 `P` 构造 $\Theta$

$$trusted_i^\tau = \Pi - suspected_i^\tau$$
## Terminating URB Algorithm

假设：$CAMP_{n,t}(-FC,P)$

<img width="886" alt="CleanShot 2023-11-22 at 12 24 06@2x 6685297c4f474da49aa71e449d89d70f" src="https://github.com/user-attachments/assets/3d096cbe-a39f-4a4f-b963-8cc249cc3014">


### Note

- `Diffuse` 函数内的循环最终会停止，因此不仅是 quiescent 的也是 terminating 的

## `<>P`: eventually perfect failure detectors

### Property


![2023-11-22 12:18 Microsoft Lens(1) 7846a887376c4351bb831ab59a81a2fb](https://github.com/user-attachments/assets/0ac72b4e-6303-4db0-b890-e466759bc4ec)


- completeness: $\exist \tau \in T: \forall \tau' \ge \tau: \forall i \in correct(F): \forall j \in faulty(F): j \in suspected_i^{\tau'}$
- eventual strong accuracy: $\exist \tau \in T: \forall \tau' \ge \tau: \forall i,j\in alive(\tau'): j \notin suspected_i^{\tau'}$

#### Note

- `<>P` 的 property 意味着，一定时间后，`<>P` 会变成 perfect failure detector `P`.

### Quiescent URB Algorithm

假设：$CAMP_{n,t}(-FC,\Theta, \Diamond P)$

<img width="886" alt="CleanShot 2023-11-22 at 12 24 06@2x cced880d438e4e0da42e84e24b681ed0" src="https://github.com/user-attachments/assets/2a2c769e-f88d-4495-9d19-b728a9cf8770">


第 (13) 行条件替换为 $rec\_by_i[m] = \{1, . . . , n\}$

#### Note

- 由于不能通过 `<>P` 构造$\Theta$，所以需要额外的条件 $\Theta$条件
- 由于 `<>P` 的  `suspected` 可能包含 arbitrary value，所以 (13) 行条件需要使用更强的条件，因此可能出现该 repeat 循环 non-terminating 的情况
- 由于 `<>P` 的 eventual strong accuracy 性质，(11) 行的条件会阻止无限发送 message，因此达到 quiescent 的性质

## `HB`: Heartbeat Failure Detectors

### Property of `HB`


前提：$HB_i^\tau \in \Z$

- completeness: $\forall i \in correct(F): \forall j \in faulty(F): \exist K : \forall \tau \in T: HB_i^\tau[j] < K$
- liveness:
	- $$\forall i,j \in \Pi: \forall \tau \in T: HB_i^\tau[j] \le HB_i^{\tau+1}[j]$$
	- $$\forall i, j \in correct(F): \forall K : \exist \tau \in T: HB_i^\tau[j] > K$$

#### Note

- completeness 意味着 faulty process 的 heart beat count 是有上界的
- liveness 意味着 heart beat count 是单调不减的，同时 non-faulty 的 heart beat count 没有上界

#### HB 的一种实现

HB 初始化为 0，process 不断广播 heart beat message，当一个 process $i$ 收到 process $j$ 的 heartbeat 后，就把 $HB_i[j] +=1$

### Quiescent URB in $CAMP_{n,t}[-FC,\Theta,HB]$

<img width="807" alt="截屏2023-11-22 22 20 59 3567b2878cef407c8d95f6b63e70f616" src="https://github.com/user-attachments/assets/768df55a-6e91-4e1f-a6ed-1e4ba00193f0">



#### Note
- 这里的 quiescent 不包括 HB 的实现中需要的 message sending，这里把 HB 当作 black box 来看
- 使用 `prev_hb` 和 `cur_hb` 来追踪 HB 是否有增加，只对增加的 receiver send message，由于 crashed process 的 HB 最终会保持不变，所以不会一直发送 message，而对于 correct process，HB 总是递增 infinitely，因此总会增加

# Shared Registers Definitions

## 基础定义

- register `R`: 提供 `R.read() -> output` 和 `R.write(input)` 两个 operation
- operation 的实际发生可以分为两个 event：
	- `invoke`：这个 event 发生于 operation 的调用
	- `reply`：这个 event 发生于 operation 结果的返回
- event 的属性包括 name of object (R), name of process ($p_i$), name of operation (read/write), parameter (input/output)，这些属性 structurally 决定了 event 的 equivalence
- 存在 absolute time（基于经典力学时空观），即假设每个 event 存在一个 global time
- $H$: set of events
- 定义 events set $H$ 的 total order 关系 $<_H$
	- $$e_1 <_H e_2 \Longleftrightarrow real\_time(e_1) < real\_time(e_2)$$
- history $\hat{H} = (H,<_H)$: set of events + set 上的 total order relations
- **local history** $H|p_i$：history $H$ 中在 process 上发生的 events， 是 $H$ 的 subsequence
- **history equivalence** relation $\equiv$: $H \equiv H' \Longleftrightarrow \forall i: H|p_i \equiv H'|p_i$
	- local history 的 equivalence 要求两个 local history 的 events 相同，且 events 的 ordering 也相同
- $\hat{H}$是 **well-formed** history：如果每一个 local history $H|p_i$ 的第一个 event 是 invoke，第二个 event 是第一个 invoke 的 reply，第三个是 invoke 依次递推（如果 events 是 finite，最后一个 event 是 reply）
- partial order of operations: $op \rightarrow_H op' \Longleftrightarrow reply[op] <_H invoke[op]$
	- **operations** partial order 的定义基于对应 invoke/reply **events** 的 total order
	- 之所以不是 total order，是因为存在 pair of operation 无法比较，被称为 overlap/concurrent
- **sequential** history $\hat{H}$: $\hat{H}$是 sequential history iff partial order $\rightarrow_H$ 是一个 total order 关系，即不存在 overlap 的 operations
	- 对于 sequential history 来说，我们只需要分析到 operation 这个粒度就行了，而不需要关注 invoke/reply events
- $\hat{H}|R$定义：the subsequence of $\hat{H}$ made up of all events involving only register $R$.(history 可能涉及多个 register)
	- if $\hat{H}$is sequential, $\hat{H}|R$ is too.
- history$\hat{H}$is **legal** iff for all register $R$, each of its read operations returns the value written by the closest preceding write in $\hat{H}|R$.
	- 注意这里的 legal 是 local 的，不是 global constraint

## Atomic history

### definition

A history $\hat{H}$ is atomic iff there exists a “witness” history $\hat{S}$ s.t.

1. $$\hat{H} \equiv \hat{S}$$
2. $\hat{S}$ is sequential and legal
3. $$\rightarrow_H \subseteq \rightarrow_S$$

### Notes

- $\hat{S}$ 被称为 $\hat{H}$ 的 linearization
- 一个 history 可能有多个 linearization
- **linearization point**: 对于 atomic history 来说，存在对应的 linearization，这意味着可以把一个 operation 的 execution 看成是在 invoke 和 reply 之间的某个时间点瞬间执行的，这个点叫做 linearization point
- atomic 又叫 linearizable

## Sequential consistent history

## definition

A history $\hat{H}$ is sequential consistent iff there exists a “witness” history $\hat{S}$ s.t.

1. $$\hat{H} \equiv \hat{S}$$
2. $\hat{S}$ is sequential and legal

### notes

- sequential consistent 又叫做 **serializable**
- 条件 (1) 意味着 $\forall i: \rightarrow_{H|p_i} \subseteq \rightarrow_S$

## Linearizable vs. Serializable

- serializable 和 linearizable 的唯一区别是，linearization 除了保留了 local order，还保留了 global order，这意味着 serialization 可能会调换不同 process 的 operation 的顺序
- linearizable 比 serializable 要更强
- linearizable 保证了对于 global 来说，write 之后的 read（即使是不同 process 的）总会读到最新的数据，legal 这一条件只是保证了 local 上 read 总是读到最新值成立

## Regular register

### Definition

a single-writer/multi-reader register with properties:

- safety
	- If the read operation is not concurrent with write operations, it returns the current value of the register (i.e., the value written by the last write in the current write sequence).
	- If the read operation is concurrent with write operations, it returns the value written by one of these writes or the last value of the register before these writes.
- liveness
	- If a correct process invokes an operation, then the operation eventually completes.

### Notes

- 可能出现 new/old inversion：后读得到的值可能是 stale 的值，指 in presence of read/write concurrency, a sequence of read operations is not required to return a sequence of values that complies with the sequence of write
	- 例如 read1，read2 先后发生，read1 和 write1， write2 concurrent；read2 和 write2 concurrent。可能出现 read1 读出的是 write2 写入的值，而 read2 读出的是 write1 的值

## Atomic register

### Definition

- All the read and write operations appear as if they have been executed sequentially (记为 $\hat{S}$，称为 linearization).
- The sequence $\hat{S}$ respects the time order of the operations (i.e., if op1 terminated before op2 started, then op1 appears before op2 in $\hat{S}$).
- Each read returns the value written by the closest preceding write in the sequence $\hat{S}$

或者更 formally（我总结的）：

所有的 execution 中的 [effective operations](#) 构成的 history 都存在 atomic history

## 比较

- regular register 中 operations 不存在 total order 关系，可能存在 concurrent 操作；但是 sequential consistent 和 atomic register 中的 operations 存在 total order 关系

# Properties of Shared Register

## Composability

### Atomicity is composable

**Theorem**: A history $\hat{H}$ is atomic iff, for each object $X$ involved in $\hat{H}$, $\hat{H}|X$ is atomic.

$\Rightarrow$ 容易证明.
$\Leftarrow$ 证明思路：

1. 任意 object 上的 history $\hat{H}|X$存在 linearization $\hat{S}_X = (S_X, \rightarrow_{S_X})$，$\rightarrow_{S_X}$ 是 total order relation 
2. 通过如下$\rightarrow_{S_X}$构造一个 $\hat{H}$上的 partial order $\rightarrow$（之所以是 partial order 可以由 global time 假设得到），这意味着对于每个单独的 object，$\rightarrow$是 total order，把所有的 object 一起考虑的时候，$\rightarrow$是 partial order
	- $$\forall X: \rightarrow_X \subseteq \rightarrow$$
	- $$\rightarrow_{H} \subseteq \rightarrow$$
3. 从 $\rightarrow$ 构造一个 linearization：$\hat{S} = (\cup S_X, \rightarrow_S)$，其中 $\rightarrow_S$ 是 total order，且满足 $\rightarrow \subseteq \rightarrow_S$. 对于 $\rightarrow$ 中的 concurrent operations，可以通过某种方式赋予 order（比如根据 process identity 排序）

#### Note

- 这里证明的 compatibility 适用于一般的 concurrent object，包括 stack… 不仅包括 register


### Sequential consistency is not composable

证明：略

Each register considers its own “logical time” in which its execution is correct. But as these logical times are independent, they cannot be combined, which prevents sequential consistency from being composable. The “real-time” reference on which atomicity is based allows it to be composable (all registers considers the same reference time).

### Impossibility of atomic register in $CAMP_{t,n}(t \ge n/2)$

There is no algorithm that builds an atomic read/write register in the system model $CAMP_{t,n}(t \ge n/2)$.


#### 证明思路

- 由于 $t \ge n/2$，可以把 $n$ 分为两组，这两组可以各自分别 crash。
- sender 的 message 的 async 的性质对于消息接收方来说和 sender 暂时 crash 了没有区别（indistinguishability argument），都是一段时间内收不到消息，所以可能出现一组 write 成功了，但另一组没有读到 latest write 的消息的可能性（由于 async 性质，这个 write 消息还没被接收到），违背了 atomicity


# Single-writer Multi-reader Regular Register

## 条件

- $$CAMP_{n,t}(t < n/2)$$
- single writer: 只有一个预先已知的 process 会 write，其他 process 不会 write
- 对于一个 writer 在 write request 之后，在 write response 之前 crash 的情况，当成是一个 write 和其他之后所有 read 都 concurrent 的情况处理



## Local variables

Each process $p_i$ has:

- $reg_i$: the current register value known by $p_i$
- $wsn_i$: writer sequence number: the sequence number associated with the value currently saved in $reg_i$

## Algorithm

<img width="896" alt="截屏2023-12-03 22 10 07 df2b3d655dc7499b91d2a489c2a014db" src="https://github.com/user-attachments/assets/6f4a2a8e-af9a-429c-9e13-0966d11e6d3f">


## Note

- read 时，使用 $wsn_i$ 来判断数据是否 stale
- write/read 时，需要依赖 majority 的 ack 来判断是否成功
	- 由于 $t < n/2$, 总存在一个 process 是 correct 的，通过这个 process 来传递正确的值
- $wsn_i$ 被用于 attach 在 write broadcast 中
- 由于 single writer，同时总是递增且全局唯一的
- $reqsn_i$ 是用于 receive read ack 时方便定位对应的发送的 serial number，可以由发送中间件实现
- 事实上只需要 `read_ack + write_ack > n / 2` 即可，不需要都达到 majority
- 之所以这个算法不是 atomic 的，是因为 read 得到的可能是正在写入的值（即存在 concurrent write 的情况），而不是已经写入成功的值

# Single-writer Multi-reader Atomic Register

## 核心思路

- force a read to write
- 把 write embed 在 read 操作中
- 这个 embedded write 想当于帮助 read 得到的 value 真正 write 成功
- 对于 SWMR regular register 来说，read 得到的不一定是已经 write 成功的值，可能是正在 write 或是由于 write process crash 而导致的 被污染的值，atomic register 在 read 时要求读到的值一定已经 write 成功了
- embed writing 不意味着违反了 single writer，因为 single writer 是指调用 `REG.write`，single writer 最大的作用是保证存在全局唯一且递增的 `wsn`.

## Algorithm

![B78876A9-4455-4CDA-A7AE-80883B156D95 945c01f7467f4da5940f68f6fc1edaf0](https://github.com/user-attachments/assets/dc06807d-a0b4-4e80-a6bf-ec7a06446f50)

- 多加了两行 N1，N2

# Multi-writer Multi-reader Atomic Register

## 环境

- $$CAMP_{n,t}(t < n/2)$$

## Intuition

- 相比于 single-writer 的场景，主要差别是 single writer 可以构造全局唯一且单调递增的 write sequence number，在 multi-writer 场景下，需要构造这样的 sequence number
- 使用 `(local_clock, process_id, operation_type)` 三元组及其字典序来构造 linearization 所需要的  operation 之间的 total order 关系
	- 其中 `operation_type = {read, write}` 且 `write < read`
- 使用 two-phase distributed algorithm 的思路
	- 第一阶段：acquire information
	- 第二阶段：update system state

## Algorithm （ABD construction）

<img width="748" alt="CleanShot 2023-12-06 at 12 07 56@2x 45ecb5e57213426bab11af0a77279962" src="https://github.com/user-attachments/assets/99df5bf2-83b7-4656-80f8-4913571be13e">


### definition

- effective read: the invoking process does not crash while executing it
- effective write: either the invoking process does not crash while executing it, or if it does crash the value it writes is returned by an effective read

### Invariants

#### 不同 effective write 的 logical clock 不同

Let `w1` and `w2` be two effective write operations timestamped `⟨sn1, id1⟩` and `⟨sn2, id2⟩`, respectively. `w1 != w2 => ⟨sn1, id1⟩ != ⟨sn2, id2⟩`.
  
其中 `⟨sn1, id1⟩` 代表 `⟨local_clock, process_id⟩ `

#### logical clock 可以反映 read/write 的 casual order 关系

Let `op1` and `op2` be two effective operations timestamped `⟨sn1, id1⟩` and `⟨sn2, id2⟩`, respectively, such that `op1` terminates before `op2` starts. We have:
If `op1` is a read or a write operation and `op2` is a read operation, then `⟨sn1, id1⟩ ≤ ⟨sn2, id2⟩`.
If `op1` is a read or a write operation and `op2` is a write operation, then `⟨sn1, id1⟩ < ⟨sn2, id2⟩`.

#### 对于每个可能的 execution，其中包含的 effective operation 都有 linearization

There is a total order `S` on all the effective operations 
(i) that respects their real-time occurrence order, and 
(ii) is such that any read operation obtains the value written by the last write operation that precedes it in `S`.

而且这个 linearization 的 total order 关系由 `(local_clock, process_id, operation_type)` 的字典序决定

# Multi-writer Multi-reader Sequentially Consistent Registers

由于 sequentially consistent 性质不是可组合的，所以没办法为单个 register 设计算法后组合起来，这里使用的算法是让每一个 register 使用相同的 physical/logical time

## Alg1. Local fast read operations

![3C952D64-B1F4-4351-869E-36841EF46958 2958950da81b4d4290273cb105b15d25](https://github.com/user-attachments/assets/fbb728a4-478b-49d0-8804-213e36720f45)

![1E5E858D-21B9-4350-8394-0996260BE4F1 a323df4a2fe5466389a961b89e637ec1](https://github.com/user-attachments/assets/2570cb8b-b3aa-4e54-9710-52fbfd4477c0)


- 注意图里的 `TO_broadcast` 指的是 total order casual order URB broadcast
- 为了构造 sequentially consistent 所需要的 total order，可以首先使用 TO+CO-URBbroadcast 把 write operations 构造 total order，接着把两个连续 write 之间的 read 按顺序排好以此来构造总的 total order
- 该算法 read 只需要读 local variable，所以是 fast read

## Alg2. Local fast write operations

![B1B88E9E-41DC-47AF-9B82-43E260AB3D5F 750b3b674b0f4c638fc57511e7f0be4d](https://github.com/user-attachments/assets/134fac3e-57c6-452f-b7fb-d5ebae5a44cf)

该算法想当于把 TO-broadcast 的接受 reply 的操作异步化

# Register with Failure Detectors

## Quorum failure detectors $\Sigma$

对于任意 process $i$，该 detectors 在任意时刻 $\tau$ 能提供一个 quorum local variable $sigma_i^{\tau}$，满足：

- intersection: $\forall i,j \in \{ 1,...,n \}: \forall \tau,\tau' \in T: sigma_i^{\tau} \bigcap sigma_j^{\tau'} \ne \phi$
- liveness: $\exist \tau \in T: \forall \tau' \ge \tau: \forall i \in correct(F): sigma_i^{\tau'} \subseteq correct(F)$

### note

- 对于 $t < n/2$这个条件来说，可以使用与构造 failure detector $\Theta$ 相同的算法构造 $\Sigma$.

## SWSR atomic register under $CAMP_{t,n}(\Sigma)$


![13D986A2-EBD1-4A56-8442-C38B0BA4256A 073e3896df794076b4b6c39cabfb2a83](https://github.com/user-attachments/assets/3807b623-4251-4cc3-a0ed-066afb3ced49)

- 和 $CAMP_{t,n}(t < n/2)$构造算法几乎一样
- REG.write 函数中会广播 write 给所有 process，然后等待某个时刻 sigma 给出的 process identity 包含于 ack 的 process identity
	- 注意 sigma 是会变的，而且由于 liveness 性质该条件 eventually 会满足

## Weakest failure detectors condition for atomic register

可以证明 $\Sigma$ 是 atomic register 的 weakest 的 failure detector condition

## Failure detectors $\Theta$ vs. $\Sigma$

- intersection 和 liveness property 合起来可以导出 failure detectors $\Theta$ 定义中的 accuracy property
	- 这意味着在任何条件下 failure detector $\Sigma$ 总是能推出 $\Theta$
- 可以证明，当 $t \ge n / 2$时，$\Theta$ 无法导出 $\Sigma$，这意味着此条件下 $\Sigma$ is strictly stronger than $\Theta$

# Consensus

## 定义

operation `propose(...)`

If a process $p_i$ invokes $propose(v_i)$ and obtains the value $w$, we say “$p_i$proposes$v_i$”, and “$p_i$decides $w$”. `propose` 需要满足如下性质：

- **validity**: A decided value is a proposed value.
- **agreement**: No two processes decide different values.
- **termination**. Each correct process decides a value.

# Total Order Broadcast

## Total order delivery

- **TO delivery**: If a process TO-delivers message $m$ before $m'$, no process TO-delivers $m'$ before $m$.

TO broadcast = URB broadcast + TO delivery property

注意：
- TO-broadcast requires that all correct processes TO-deliver the same sequence of messages, and each faulty process TO-delivers a prefix of this sequence.
- Total order broadcast 不意味着 FIFO 或者 causal order (CO)，因为 total order 只保证了所有 process 收到的顺序一样，但不保证按照某一特定顺序。
- 因此存在如下概念：
	- TO URB
	- TO+FIFO URB
	- TO+CO URB
- 在现实中，可能并不需要 total order 的特性，比如 A 专款给 B 和 C 专款给 D 两个 message 并不一定需要保证顺序，也就是说 partial order broadcast 也就够了

## Consensus and TO-broadcast Are Equivalent in $CAMP_{n,t}(\phi)$

$CAMP_{n,t}(CONS)$, $CAMP_{n,t}(TO-broadcast)$ 拥有相同的 computability power

### From Consensus to TO-broadcast

#### Algorithm

<img width="784" alt="CleanShot 2023-12-15 at 19 17 40@2x 8ef054e646f445e6ad96899afee1566e" src="https://github.com/user-attachments/assets/acc3803a-bd02-4f57-bd44-46daf0a1bba8">


Note:

- order message 的顺序是任意的，因为 total order 只保证了所有 process 的 message 顺序一致，而没有保证顺序具体是什么

### From TO-broadcast to Consensus

<img width="768" alt="CleanShot 2023-12-15 at 19 28 22@2x fb46af16efef42b1b94a5d7921680b15" src="https://github.com/user-attachments/assets/cadc5b0f-7f07-43cf-b364-7ca2697e0e1c">


## Universal Construction for Replicated State Machine

<img width="835" alt="CleanShot 2023-12-15 at 19 49 11@2x 836b8db6f57446248bb5d1d38eaafe31" src="https://github.com/user-attachments/assets/d55f9b0f-0f78-48e1-aa66-d5326877c4d3">

Note:

- `TO_broadcast` 和 `TO_deliver` 都是 blocking 的
- msg 包括三个参数 `(operation, parameter, process_id)`
- $\delta$是状态转移函数，假设是 deterministic 的
- 之所以叫 universal 是因为，这个 construction 没有假设 concurrent object 的具体性质，只要求存在 total order process

## Ledger Object

- 例子：blockchain
- list of record，提供两个操作：read（snapshot the list），append（append a record to the list）

### Atomic ledger

#### definition

- If the invoking process does not crash during its execution, an invocation of read() or append() terminates.
- The operations read() and append() appear as if they have been executed sequentially (let S be the corresponding sequence), and this order is such that if the operation op1 terminated before the operation op2 started, then op1 appears before op2 in S.
- The value returned by an invocation of read() is the sequence of records starting from the first record until until the last record appended to the ledger before the invocation of this read operation.

#### note

##### vs. shared register

A read/write register allows a value v to be overwritten before being read by a process; when this occurs, it is as if the value v had never been written in the register. This is not possible with objects such as a ledger, a stack, or a queue, in which no value can be “lost”.

##### vs. replicated state machine

- ledger 保留了所有的 record，state machine 只保留了最终的 state
- 两者可以互相实现

#### computability power

- $CAMP_{n,t}(CONS)$, $CAMP_{n,t}(TO-broadcast)$ 和 $CAMP_{n,t}(LEDGER)$拥有相同的 computability power，即可以两两相互实现

# FLP Theorem

 **TLDR**: consensus agreement abstraction cannot be implemented in $CAMP_{n,t}(\phi)$.

在 CAMP 的条件下，如果不增强假设，不可能构造 consensus agreement algorithm

## Intuition

- 在 async + crash failure 假设下，process 无法区分其他 process 是 communication 太慢了还是 crash 了
	- 这意味着 process 无法决定是否需要继续等待，如果停止等待则可能违反 safety property（correct process 应该正确得到处理），如果继续等待则可能违反 liveness property（操作应该返回）

## 实际应用

来自 Designing Data-intensive Application 这本书

> FLP结论是基于异步系统模型而做的证明，这是一个非常受限的模型，它假定确定性算法都不能使用任何时钟或超时机制。如果算法可以使用超时或其他方法未检测崩溃节点（即使怀疑可能是误报），那么可以实现稳定的共识方案[^1]。另外，即使算法使用了随机数来 检测节点故障 [^2] 也可以绕过FLP结论。因此，FLP结论有其重要的理论意义，但对于实际的分布式系统通常达成共识是可行的。

[^1]:	Unreliable Failure Detectors for Reliable Distributed Systems

[^2]:	Another Advantage of Free Choice: Completely Asynchronous Agreement Protocols

# Weakest failure detector for consensus

failure detector $\Sigma \times \Omega$ 是 CAMP 下实现 consensus 的最弱 failure detector

其中 $\Sigma$ 是 quorum failure detector，$\Omega$是 eventual leader failure detector，定义如下：

- validity: $\forall i \in N: \forall \tau \in T: leader_i^\tau \in N$
- eventual leadership: $\exist l \in correct(F), \exist \tau \in T: \forall \tau' \ge \tau: \forall i \in correct(F): leader_i^{\tau'} = l$


**intuition**: eventually all these local variables $leader_i$ contain forever the identity of the same non-faulty process, 这个 process 被称为 leader

## note

- 由于 $t < n/2$能 reduce 得到 $\Sigma$，所以 $CAMP_{t,n}(t < n/2)$下最弱的 failure detector 也是 $\Omega$.
- 可以用 eventual perfect failure detector `<>P` 构造 $\Omega$，只需要取 `<>P` 的 $node\_set - suspected$集合中 process id 最小的作为 leader 即可

# Non-blocking Atomic Commit

NBAC 提供了一个 operation `nbac_propose()`, 输入是 `{yes, no}`，输出是 `{commit, abort}`

NBAC 的定义：

![55384AEB-411F-4E30-A746-5F2B19760D1B 1bbbcc131c8a45f1a4397a474528adae](https://github.com/user-attachments/assets/ce93b613-9070-4584-92be-be477f341607)

NBAC 和 consensus 的主要区别是，failure pattern 不仅出现在 termination 这个条件中，也出现在 obligation 这个条件中。 NBAC 要求，在 good circumstances 时，decision must be “commit”.

# Classic Paxos

对应代码实现：[https://github.com/cjwcommuny/toy-paxos-classic](https://github.com/cjwcommuny/toy-paxos-classic)

## Alpha Communication Abstraction

定义 communication operation `alpha(r, v)`, 其中参数 r 是 round，对于单个 process 来说，round 单调递增，且 round 全局 unique，`alpha(r, v)` 满足如下条件：

- Alpha-validity. The value returned by an invocation `alpha(r, v)` is either ⊥, or a value `v′` such that there is a round `r′ <= r` and `alpha(r′, v′)` has been invoked by some process.
- Alpha-agreement. Let alpha(r,−) and alpha(r′,−) be two invocations that return v and v′, respectively. We have, $(v = \perp) \vee (v' = \perp) \vee (v=v')$
- Alpha-convergence. If the invocation `I = alpha(r,−)` is such that any invocation `I′ = alpha(r′,−)`, which (started before `I` terminates), where `r′ < r`, `I` returns a non-⊥ value.
- Alpha-termination. Any invocation `alpha()` by a correct process terminates.

### 解释

- alpha object 可以看作 shared one-shot storage object，最开始存储的是 $\perp$，之后存储第一个 value。如果同时被多个 process 访问，会返回 $\perp$，如果顺序访问，则返回自己存储的值
- 这里的 alpha 也被叫做 write-once register

### Alpha 在 $CAMP{t,n}(t<n/2)$ 下的实现

<img width="732" alt="CleanShot 2023-12-31 at 22 50 23@2x 078cd366864b4c179b49da31c9f54d93" src="https://github.com/user-attachments/assets/b43b7646-04a2-4868-adec-7d301f3521de">


#### 概念解释

每个 process $i$ 有如下变量：
- $value_i$: 用于存储值
- $lre_i$: last round entered, initialized to 0. 用于标记 process $i$ 最后一次被哪个 process 读过
- $lrww_i$: the number of the last round with write，用于标记 $value_i$ 的写入 round number

#### 核心思路

- 通过 majority read + majority write 保证不存在并发冲突
- Stage-1 通过 majority read 获取各个 process 的 value，并标记（通过 lre）这些 value 被自己读过
- Stage-2 如果查看各个 process 的 value，如果已经有 process 写过，将在 stage-3 帮助写这个 value；如果没有 process 写过 value，则在 stage-3 尝试写入自己的 value
- Stage-3 通过 majority write 尝试写入 stage-2 决定的 value，这里的 write 会查看 lre 查看是否在自己读过之后还有其他 process 也读过，该算法只允许最后读过的 process 去写
	 
## Consensus for $CAMP_{t,n}(t <n/2, \Omega)$

<img width="569" alt="CleanShot 2023-12-31 at 22 45 57@2x 1de86e7c88694989accbd6baad49fc50" src="https://github.com/user-attachments/assets/c40dc39e-97a1-4353-add1-48535e405ac4">


- 这里 `leader` 由 $\Omega$ 提供
- 第 $i$ 个 process 的第 $k$ 个 round number 是 $k \times n + i$，其中 $n$ 是 process 总数
	- 这个也可以用 tuple `(serial_num, process_id)` 
- 该算法分离了 $t<n/2$ 和 $\Omega$ 两个条件
- 该算法使用 $\alpha$ 保证了 safety（validity & agreement），$\Omega$ 保障了 liveness（termination）
- $\Omega$ 的作用是打破对称性，如果没有 $\Omega$，可能出现多个 process 无法 progress 的情况，因此需要唯一的一个 leader 来最终拍板

## Implementation

由于在 async 假设下，实际上 $\Omega$ 无法实现，所以 Paxos 只保证了 consensus 的 agreement 和 validity 两个条件 而不保证 termination 条件