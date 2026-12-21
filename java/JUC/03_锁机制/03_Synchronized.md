## 先搞清楚锁的是谁

`synchronized` 有三种用法，锁的对象不一样：

| 写法 | 锁的对象 |
|---|---|
| `synchronized (obj)` | 括号里的 `obj` |
| `synchronized` 修饰实例方法 | 当前实例 `this` |
| `synchronized` 修饰静态方法 | 当前类的 `Class` 对象 |

只有**锁同一个对象**的线程才互斥。它是可重入的，退出同步块（包括异常退出）会自动释放锁；但释放锁不会回滚业务数据。

## 底层原理：字节码 + Monitor

### 字节码层面

- **同步代码块**：编译成 `monitorenter` 和 `monitorexit` 指令；编译器还会为异常路径生成一个 `monitorexit`，保证抛异常也能释放锁。
- **同步方法**：方法访问标志里加 `ACC_SYNCHRONIZED`，JVM 调用方法时隐式加锁、返回时解锁。

### JVM 层面

每个对象都关联一个监视器（Monitor），HotSpot 用 **ObjectMonitor** 实现。锁膨胀后，对象头的 Mark Word 指向这个 ObjectMonitor：

- `_owner`：当前持有锁的线程；
- `_recursions`：重入次数；
- `_EntryList` / `cxq`：竞争锁的等待队列；
- `_WaitSet`：调用 `wait()` 后等待通知的线程。

锁状态（无锁 → 偏向锁 → 轻量级锁 → 重量级锁）和升级过程见 [锁升级](01_锁升级.md)。

## 保证了什么：原子性、可见性、有序性

- **原子性**：临界区同一时刻只有一个线程执行。
- **可见性**：**解锁 happens-before 后续对同一监视器的加锁**，前一个线程在临界区里的写入，对下一个拿到锁的线程可见。
- **有序性**：临界区里的操作在解锁前完成，锁的获取和释放限制临界区内外的重排。

注意：锁只保护**用同一把锁**的访问。只让写方加锁、读方直接读普通字段，并不能建立同样的保证。

## wait / notify 和 Monitor

- `wait()` / `notify()` / `notifyAll()` 必须在**持有同一个对象监视器**的同步块里调用，否则抛 `IllegalMonitorStateException`。
- `wait()`：释放锁并进入 `_WaitSet` 等待；被 `notify` 唤醒后要**重新竞争锁**，拿到锁才从 `wait()` 返回。
- `notify()`：只是把等待线程移到竞争队列，**不会释放锁**；当前线程退出同步块后，等待线程才有机会拿到锁。
- 等待条件要用 `while` 循环检查，防止虚假唤醒和条件被其他线程改变。

## synchronized 的限制

- 等待获取锁不能设置超时，也不能被 `interrupt()` 中断（线程停在 BLOCKED）。
- 不能非阻塞尝试获取锁。
- 不能指定公平锁/非公平锁。
- 一个监视器只有一个等待集合，不能像 `Condition` 那样为多个条件分别建等待队列。
- 等待锁时会继续持有已经拿到的其他锁，锁顺序不当会死锁。

需要超时、可中断、公平锁、多个条件队列时，用 [ReentrantLock](04_ReentrantLock.md)。

## 面试怎么答

问“说说 synchronized 的原理”时，按这条线答：

1. **用法**：锁的是 `this`、`Class` 对象或指定对象，同一个锁对象才互斥；可重入；异常退出自动释放。
2. **字节码**：同步代码块是 `monitorenter`/`monitorexit`，同步方法是 `ACC_SYNCHRONIZED`。
3. **JVM 实现**：每个对象关联 Monitor，HotSpot 用 ObjectMonitor；锁状态记在 Mark Word 里，JDK 8 有偏向锁 → 轻量级锁 → 重量级锁的升级。
4. **内存语义**：解锁 happens-before 后续加锁，保证可见性；临界区保证互斥。
5. **局限**：不支持超时、中断、公平、多条件，这些场景用 ReentrantLock。

**一句话记住：** synchronized 是 JVM 层的监视器锁：字节码加解锁，Monitor 负责互斥和等待队列，Mark Word 记录锁状态。
