InfluxDB 写 WAL 用了两个 loop，一个 async context 的 loop 负责 buffer 数据 + insert batch，一个 sync loop 用于写 WAL（如下图所示）。

之所以写 WAL 时不用 tokio 异步是因为 tokio 异步其实不太适合文件相关操作，更适合网络相关操作。

Tokio 默认操作文件没有使用 io-uring 之类的异步 IO 接口，而是使用类似 `spawn_blocking` 的机制相当于开了独立线程去操作，tokio 的异步文件读写不会比使用线程池更快。这点在 tokio 的 [教程](https://tokio.rs/tokio/tutorial#when-not-to-use-tokio) 中也有说明。

![wal](https://github.com/user-attachments/assets/73c0e09b-8ee1-49f0-9eb2-b78edde7e8b6)

## 相关讨论

- https://users.rust-lang.org/t/tokio-copy-slower-than-std-io-copy/111242