# 文件读写与 Page Cache

## 一句话定位

Page Cache 是内核用**空闲内存缓存的文件页**。read 时数据如果在 Page Cache 就直接从内存拿，不在才去读磁盘；write 默认先写进 Page Cache，之后由内核回写到磁盘。

## 谁在用 read/write？什么时候调用？

- **read/write 是系统调用**（C 库函数封装了系统调用），由**应用进程**调用，用 fd 指定操作哪个文件。
- 语言和框架在底层替应用调用：Java 的 `FileInputStream.read()`、`FileOutputStream.write()` 最终也会走到系统调用（JVM 或缓冲流里通常还先有一层自己的缓冲）。
- **什么时候调用**：
  - 想把**文件内容读到自己的 buffer** 里处理 → `read`：读配置、读文件内容、复制文件、上传下载读文件块。
  - 想把**应用 buffer 里的数据写进文件** → `write`：写日志、保存文件、把读到的数据写到另一个文件。
- Page Cache 不用应用操心：read 未命中时内核自动读盘并填缓存，write 之后的回写也由内核后台做。

```text
应用读 a.txt 的前 4 个字节：
  open("a.txt")  → fd=3
  read(3, buf, 4) → 内核准备好文件页，复制 4 字节到 buf
  close(3)
```

read/write 也不只用于文件：Socket、管道等也是 fd，同样用 read/write（或 recv/send）收发；这里讲的是文件场景。

## Page Cache 是什么

- 内核管理的**文件内容缓存**，单位是页（常见 4KB）。
- 和 CPU Cache、应用 buffer 不是一回事：CPU Cache 是硬件缓存内存数据，Page Cache 是内核内存缓存文件页，应用 buffer 是用户态内存。
- 同一个文件范围被多个进程/多个 fd 读，共用同一份 Page Cache，不是每个 fd 一份副本。

## read 的流程

```text
read(fd, buf, n)
  → 查 Page Cache 有没有要读的文件页
      命中   → 直接拷贝到应用 buffer
      未命中 → 从磁盘读入 Page Cache → 再拷贝到 buffer
  → 返回实际读到的字节数
```

- read 返回实际读到的字节数，可能小于请求值；返回 0 表示文件读完（EOF），返回 -1 表示出错。
- 成功读取会推进文件偏移。

## write 的流程

```text
write(fd, buf, n)
  → 把数据从应用 buffer 拷贝到 Page Cache
  → 对应文件页标记为脏页
  → write 返回
  → 之后内核在合适的时机把脏页回写到磁盘
```

- write 返回成功 = 数据已经交给内核（在 Page Cache 里），**不代表已经写到磁盘**。
- 其他进程随后读同一文件范围，能从 Page Cache 看到新数据；但断电可能丢。
- write 也可能只写入部分字节，返回值是实际写入的字节数。

## 常见追问

- **Page Cache 是什么？** 内核用内存缓存的文件页，读命中就不用访问磁盘。
- **read/write 是谁在调用？** 应用进程（或它用的语言/框架库）调用，传入 fd；Java 的流最终也会走到系统调用。
- **什么时候需要调用 read/write？** 要把文件数据读进应用 buffer 时调 read，要把应用 buffer 的数据写进文件时调 write。
- **read 一定会读磁盘吗？** 命中 Page Cache 就不读，未命中才读磁盘。
- **write 返回就落盘了吗？** 没有，write 只是写进 Page Cache 并标记脏页，之后由内核回写；要落盘用 fsync。
- **为什么写完别的进程能立刻读到？** 大家读的是同一份 Page Cache，内存里的修改对彼此可见；但这不代表已经持久化。
- **Page Cache、CPU Cache、应用 buffer 的区别？** CPU Cache 缓存内存数据，Page Cache 缓存文件页，应用 buffer 是用户态内存。
- **Page Cache 会不会占满内存？** 会尽量利用空闲内存，内存紧张时干净页可丢弃、脏页回写后可回收。

**一句话记住：** Page Cache 是内核用内存缓存的文件页：read 命中直接拿、未命中才读盘；write 先写进 Page Cache 变脏页就返回，之后内核回写磁盘——write 返回不等于落盘，要持久化得 fsync。

持久化边界见 [回写与持久化](回写与持久化.md)。
