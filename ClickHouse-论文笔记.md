本篇是论文 "Schulze, R., Schreiber, T., Yatsishin, I., Dahimene, R., & Milovidov, A. ClickHouse-Lightning Fast Analytics for Everyone" 的笔记

## MergeTree-engine

### 写入

![write](https://github.com/user-attachments/assets/ce3f2989-3986-4ff6-9abc-716342135f14)

clickhouse 写入有两种模式：sync/async

对于 sync 模式，每次写入都会建一个 part，由于建 part 有 overhead，所以最好是 bulk insert。bulk insert 会带来数据延迟，所以可以用 async mode 替代。async mode 下，clickhouse 会把数据缓存在 buffer 中，buffer 的 freeze 规则是 buffer size 超限或 TTL expire。

clickhouse 不使用 WAL，直接把 part 写入 disk

small parts 会被 merge 为更大的 parts，merge 过程中的 source parts 会被标记为 inactive 并在 reference count 归零后删除。

**Idempotent inserts**:

[https://kb.altinity.com/altinity-kb-schema-design/insert\_deduplication/](https://kb.altinity.com/altinity-kb-schema-design/insert_deduplication/)

> the server maintains hashes of the N last inserted parts (e.g. N=100) and ignores re-inserts of parts with a known hash. Hashes for non-replicated and replicated tables are stored locally, respectively, in Keeper.

> For more control over the deduplication process, clients can optionally provide an insert token that acts as a part hash.

clickhouse insert 时不会主动调用 fsync：

> In practice, most of ClickHouse’s write-heavy decision making use cases even tolerate a small risk of losing new data in case of a power outage.

### 数据结构

database -\> table -\> partition -\> parts

和 LSM 树不同，Clickhouse 的 parts 都在同一层：

> Compared to LSM trees and their implementation in various databases, ClickHouse treats all parts as equal instead of arranging them in a hierarchy. As a result, merges are no longer limited to parts in the same level.

Part 的结构类似于 parquet 这类 hybrid storage model，一般一个 part 只包含一列，如果一列很小，会包含多列。
Part 按行划分为 granules（默认是 8192 行）：

> A granule represents the smallest indivisible data unit processed by the scan and index lookup operators in ClickHouse.

读/写的最小单位是 block（默认 1 MB），一个 block 包括多个连续的 granule
压缩是以 block 为单位进行的

### data replication

Replication log 用于记录 operation，具体 operation 的内容（比如 insert records）需要到对应 node 获取

![replication](https://github.com/user-attachments/assets/2e89fb80-243d-498b-b8e0-642922e0799e)

只保证 Eventually consistency

> Nodes advance the state of a table using three operations: 1. Inserts add a new part to the state, 2. merges add a new part and delete existing parts to/from the state, 3. mutations and DDL statements add parts, and/or delete parts, and/or change table metadata, depending on the concrete operation. Operations are performed locally on a single node and recorded as a sequence of state transition in a global replication log.

> The replication log is maintained by an ensemble of typically three ClickHouse Keeper processes which use the Raft consensus algorithm

> the replication log is replayed asynchronously on all other nodes


