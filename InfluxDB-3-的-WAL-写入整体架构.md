用了两个 loop，一个 async context 的 loop 负责 buffer 数据 + insert batch，一个 sync loop 用于写 WAL：

![wal](https://github.com/user-attachments/assets/73c0e09b-8ee1-49f0-9eb2-b78edde7e8b6)
