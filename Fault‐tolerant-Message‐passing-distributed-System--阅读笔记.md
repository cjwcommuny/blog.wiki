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


