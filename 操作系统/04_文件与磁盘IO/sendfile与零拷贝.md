## sendfile 让内核组织文件发送

以 Linux 从普通缓冲文件向 TCP Socket 原样发送为例：

```c
sendfile(socket_fd, file_fd, &offset, count);
```

应用指定来源、目标、偏移和数量，内核组织发送。文件内容可以绕过应用 buffer，业务选择和错误处理仍由应用负责。

## 三种路径到底少了哪次复制

```text
read + write：
磁盘 → DMA → Page Cache
    → CPU 复制① → 应用 buffer
    → CPU 复制② → Socket 发送数据 → DMA → 网卡

mmap + 普通 Socket write：
应用通过映射访问文件页 → CPU 复制 → 网络发送数据 → DMA → 网卡

支持文件页引用发送的 sendfile：
磁盘 → DMA → Page Cache → 发送队列引用文件页
                         → 驱动安排网卡读取这些数据 → 网络
```

文件已缓存时，可以省掉本次磁盘读取。第三条路径依赖系统和硬件支持，Scatter-Gather 等能力可以把协议头与文件数据分散在不同区域组织发送。

| 方式 | 典型文件内容 CPU 复制 |
|---|---|
| read + 普通 write | 两个主要复制环节 |
| mmap + 普通 write | 通常省掉第一个，仍有第二个 |
| 支持页引用的 sendfile | 可以省掉上述两个整块复制环节 |

**这个计数只描述这些路径中的文件内容复制，不是所有机器和实现的固定总次数。** 协议头、元数据和其他处理仍可能复制。

## 文件页引用不会作为指针传到对端

file_fd 让本机内核找到文件，页引用让内核、驱动找到 RAM 里的数据。真正发到网络上的是字节内容，不是 fd、内存指针或整个 Socket 对象。

Socket 发送队列仍存在，只是可以引用原文件页。Linux 手册要求：采用这类零拷贝支持时，转移的文件范围在接收端消费前保持不变；sendfile 返回本身不能说明对端已消费。

## 零拷贝没有消除其他成本

RAM、DMA、协议栈、驱动、调度和完成处理都还在。sendfile 通常仍使用 Page Cache，冷文件需要读取，非阻塞 Socket 也不保证文件侧绝不等待。

返回值可能只覆盖部分发送，要处理剩余数据、EAGAIN 和错误。它不保证对端应用已读到，更不保证业务持久化。

需要用户态解析、转换或加密时，可能要额外路径或专门的卸载支持。减少复制、减少调用、优化就绪等待是三个不同方向。

参考：[Linux sendfile 手册](https://man7.org/linux/man-pages/man2/sendfile.2.html)。
