## 面试常问：有了 synchronized，为什么还要 ReentrantLock

| | synchronized | ReentrantLock |
|---|---|---|
| 是什么 | JVM 关键字，字节码层加解锁 | JDK 类，基于 AQS |
| 加锁/解锁 | JVM 自动完成，异常也会释放 | 手动 `lock()` / `unlock()`，必须在 `finally` 里解锁 |
| 可重入 | 是 | 是，`state` 计数 |
| 超时/非阻塞 | 不支持 | `tryLock()`、`tryLock(timeout, unit)` |
| 等待可中断 | 不支持（等待锁时不能中断） | `lockInterruptibly()` |
| 公平性 | 不支持 | 构造参数 `true` 开启公平锁 |
| 多个条件队列 | 只有一个等待集合（wait/notify） | 一个锁可以创建多个 `Condition` |
| 锁升级 | JDK 8 有偏向/轻量级/重量级锁 | 基于 AQS 队列 + CAS + park/unpark |

**JDK 6 之后 synchronized 优化了很多，普通场景性能差不多；ReentrantLock 的优势是灵活，不是“一定更快”。**

## 它怎么实现可重入

ReentrantLock 内部有一个 `Sync` 继承 AQS：

- `state`：重入次数；
- `exclusiveOwnerThread`：当前持有锁的线程（AQS 提供）。

流程：

- 首次获取：`state` 从 0 CAS 改成 1，记录持有者；
- 重入：当前线程就是持有者，`state++`（不用 CAS，只有持有者能改）；
- 解锁：`state--`，减到 0 才真正释放锁、清空持有者并唤醒等待线程。

所以 `lock()` 了几次，就要 `unlock()` 几次。可重入的细节见 [锁的可重入性](05_锁的可重入性.md)。

和 synchronized 一样，ReentrantLock 的解锁 happens-before 后续加锁，保证共享变量的可见性。

## 加锁流程：以非公平锁为例

1. `lock()` 先直接 CAS 抢一次：`state` 从 0 改成 1，成功就设置持有者，结束。
2. 抢不到就进入 AQS 的 `acquire(1)`：再调一次 `tryAcquire(1)` 尝试；还失败就 `addWaiter` 入队。
3. 入队后在 `acquireQueued` 里循环：前驱是头节点时再尝试获取；拿不到就把前驱状态设为 `SIGNAL`，然后 `park` 挂起。
4. 解锁时 `unpark` 唤醒后继线程，被唤醒的线程重新尝试获取。**`unpark` 只是给一次重新竞争的机会，不是把锁直接交过去。**

公平锁和非公平锁的区别：公平锁的 `tryAcquire` 会先检查队列里有没有等待者（`hasQueuedPredecessors()`），有就排队；非公平锁允许新线程直接插队。AQS 的队列细节见 [AQS 数据结构](../03_核心引擎/02_AQS/01_数据结构.md)。

## 几种加锁方法

| 方法 | 等待时能否中断 | 超时 | 行为 |
|---|---|---|---|
| `lock()` | 不能 | 无 | 等到拿到锁；等待中被中断不会放弃，拿到锁后中断状态保留 |
| `lockInterruptibly()` | 能 | 无 | 等待中被中断抛 `InterruptedException`，放弃获取 |
| `tryLock()` | 不等待 | 立即 | 立即尝试，成功 true，失败 false；公平锁也可能插队 |
| `tryLock(timeout, unit)` | 能 | 有 | 等不到返回 false，等待中可被中断 |

## 正确用法：unlock 必须放 finally

```java
lock.lock();
try {
    // 访问共享状态
} finally {
    lock.unlock();
}
```

`tryLock()` 只在返回 `true` 的分支里进入 `try-finally`。忘记 `unlock()` 会死锁；加锁几次就要解锁几次，多解锁会抛 `IllegalMonitorStateException`。

## Condition：同一把锁，多个等待条件

`lock.newCondition()` 可以创建多个条件队列，比如有界队列的“非空”和“未满”，不用像 `synchronized` 那样所有等待线程挤在一个等待集合里。

```java
lock.lock();
try {
    while (!ready) {
        condition.await();
    }
    useData();
} finally {
    lock.unlock();
}
```

- `await()`：必须在持有锁时调用；等待时释放锁（全部重入次数），被 `signal` 后重新竞争锁，拿到锁才返回并恢复重入次数。
- `signal()` / `signalAll()`：也必须在持有锁时调用；把等待线程从条件队列转到同步队列，**不释放锁**，当前线程 `unlock()` 后等待者才能继续。
- 必须用 `while (!条件) await();`，不能把被唤醒当成条件一定成立。

## 面试常追问

- **公平锁怎么实现？** `FairSync.tryAcquire` 先调用 `hasQueuedPredecessors()` 看队列里有没有前驱，有就排队；非公平锁直接 CAS 抢。
- **公平锁一定严格按顺序吗？** 不保证线程调度顺序；公平锁只是不允许随意插队，重入可以直接成功，无参 `tryLock()` 在公平锁下也允许插队。
- **`lock()` 等待时被中断会怎样？** 不会放弃等待，继续等；拿到锁后中断状态保留，需要业务自己检查。
- **`tryLock()` 和 `tryLock(timeout, unit)` 区别？** 前者立即返回 true/false；后者会等待到成功、超时（false）或中断（异常）。
- **ReentrantLock 有锁升级吗？** 不走 HotSpot 的偏向/轻量级/重量级锁升级，而是基于 AQS 队列 + CAS + park/unpark；无竞争时同样通过 CAS 获取 `state`。
- **ReentrantLock 一定比 synchronized 快吗？** 不一定，普通场景性能接近；需要超时、可中断、公平锁、多条件队列时才有明显优势。

## 一句话记住

**ReentrantLock = AQS 的 `state` 重入计数 + 队列排队 + `park/unpark` 阻塞唤醒；和 synchronized 语义类似，但多了超时、可中断、公平锁和多个 Condition。**
