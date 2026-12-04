ReentrantLock 用 AQS 管理独占状态和等待队列：state 表示重入次数，持有者字段记录线程身份。

## 先看正确的释放方式

```java
lock.lock();
try {
    // 访问由这把锁保护的共享状态
} finally {
    lock.unlock();
}
```

成功加锁以后再进入 try，确保 finally 只释放自己拿到的锁。使用 tryLock 时，则只在返回 true 的分支中进入这套结构。每次成功重入都要对应一次 unlock。

## 获取方式

| 方法 | 行为 |
|---|---|
| lock | 等到取得锁，不因中断取消获取 |
| lockInterruptibly | 等待可中断，中断时抛 InterruptedException |
| tryLock() | 立即尝试，失败返回 false；即使公平锁也可能插队 |
| tryLock(timeout, unit) | 可等待、超时和中断，遵守锁的公平策略 |

公平设置照顾排队等待者，不能保证每个线程的调度顺序。超时也不自动释放线程已经持有的其他锁，需要代码自己安排退出和清理。

## Condition：同一把锁，多个等待条件

AQS 的同步队列负责争锁。每个 Condition 可以维护独立的条件队列，比如有界队列的“非空”和“未满”，无需每次唤醒所有类别的线程。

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

await 要先持有锁，等待时释放全部重入持有，返回前重新获取并恢复持有次数。必须用 while 检查条件，不能把唤醒等同于条件一定成立。

这个 Condition 的 signal 也要求持有锁，把条件等待者转到同步队列，**不立即释放锁，也不直接执行等待者**。它需要重新获得锁后才能继续。

JDK 8 在转移过程中会建立前驱唤醒关系；如果前驱已取消或状态设置失败，也可能提前 unpark，避免等待者无人唤醒。醒来后仍要执行获取循环，不能概括成“只负责清理节点然后继续睡”。

ReentrantLock 的单次获取、释放有与监视器锁相应的内存效果。JVM 可以检测部分由它形成的独占锁死锁，但业务条件、外部服务或线程池依赖环不一定被自动识别。
