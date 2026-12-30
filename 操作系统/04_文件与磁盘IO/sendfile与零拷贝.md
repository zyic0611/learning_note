# sendfile 与零拷贝

## 一句话定位

sendfile 让内核**直接把文件内容发送到 Socket**，不用先读到应用 buffer 再写出去。配合支持页引用的实现，文件数据从 Page Cache 直接交给网卡发送，省掉两次 CPU 复制——这就是常说的“零拷贝”。

## 传统 read + write 的路径

```text
磁盘 → DMA → Page Cache
     → CPU 复制① → 应用 buffer
     → CPU 复制② → Socket 发送缓冲 → DMA → 网卡
```

- 两次 CPU 拷贝：Page Cache → 应用 buffer，应用 buffer → Socket 缓冲。
- 两次 DMA：磁盘 → 内存，内存 → 网卡。

## sendfile 的路径

```c
sendfile(socket_fd, file_fd, &offset, count);
```

```text
磁盘 → DMA → Page Cache
     → 发送队列直接引用文件页（不复制到应用 buffer）
     → 网卡 DMA 读取这些数据发送
```

- 省掉两次 CPU 复制，文件内容不经过用户态。
- 依赖内核和硬件支持（如 Scatter-Gather）。

## 三种方式对比

| 方式 | 文件内容的 CPU 复制 |
|---|---|
| read + write | 2 次 |
| mmap + write | 1 次（省掉 Page Cache → 应用 buffer） |
| sendfile（支持页引用） | 0 次 |

## 零拷贝不是没有成本

- 数据仍要 DMA 搬运，协议栈、网卡、中断、调度都有成本。
- 文件不在 Page Cache 时仍要读磁盘。
- sendfile 返回不代表对端已收到或处理；可能只发了一部分，要处理剩余数据和错误。
- 省的是 CPU 复制，不是网络传输时间。

## 常见追问

- **零拷贝是什么？** 减少或消除 CPU 在用户态和内核态之间复制数据；sendfile 是典型实现。
- **read + write 有几次拷贝？** 2 次 DMA + 2 次 CPU 拷贝。
- **sendfile 省了哪两次？** Page Cache → 应用 buffer、应用 buffer → Socket 缓冲这两次 CPU 拷贝。
- **mmap + write 是零拷贝吗？** 不是，只省了第一次 CPU 拷贝，仍有 1 次。
- **sendfile 适合什么场景？** 文件 → Socket 原样发送，如静态文件服务、Kafka 等。
- **sendfile 有什么限制？** 只能发送文件到 Socket；需要用户态处理/加密时不适用；返回不代表对端收到。
- **零拷贝是不是不用 CPU？** 不是，DMA、协议栈处理仍要 CPU。

## 面试怎么答

1. **传统路径**：read + write 有 2 次 CPU 复制 + 2 次 DMA。
2. **sendfile**：内核直接把文件页引用放进发送队列，省掉两次 CPU 复制（零拷贝）。
3. **mmap + write**：只省掉第一次 CPU 复制，仍有 1 次。
4. **边界**：零拷贝省的是复制，不是网络传输、协议栈和 DMA 成本；sendfile 返回不代表对端收到。

**一句话记住：** read+write 要 2 次 CPU 复制 + 2 次 DMA；sendfile 让文件页从 Page Cache 直接进发送队列，省掉两次 CPU 复制，这就是零拷贝——省的是复制，不是网络传输和所有开销。

参考：[Linux sendfile 手册](https://man7.org/linux/man-pages/man2/sendfile.2.html)。
