# ParNew 收集器

## 一句话定位

ParNew 是 **Serial 的多线程版**：回收年轻代，复制算法，STW，只是 GC 线程从一个变成多个。**并行不等于并发**：多个 GC 线程一起干，但应用线程仍然停着。

## 并行和并发

| | 并行（Parallel） | 并发（Concurrent） |
|---|---|---|
| 谁和谁同时 | 多个 GC 线程同时工作 | GC 线程和应用线程同时工作 |
| 应用线程 | 暂停（STW） | 继续运行 |
| 例子 | ParNew 的回收阶段 | CMS、G1 的并发标记 |

## PLAB：多线程复制的局部缓冲

多个 GC 线程复制存活对象时，都要往 Survivor 或老年代分配空间。如果都抢同一个分配指针，就会竞争。

**PLAB（Promotion Local Allocation Buffer）** 给每个 GC 线程一块本地缓冲，worker 在自己的 PLAB 里用指针碰撞快速分配，用完再申请新的。竞争从“每次分配”降到“补充缓冲”。

## 为什么总和 CMS 一起讲

ParNew 在实践里主要作为 **CMS 的新生代搭档**：年轻代 ParNew 复制，老年代 CMS 并发回收。Parallel Scavenge 是另一套以吞吐为目标的组合，和 CMS 不是常规搭配。

> CMS 在 JDK 14 被移除（JEP 363），ParNew + CMS 这套组合现在更多是面试和历史知识。
