## DCL 要解决什么

DCL（Double-Checked Locking，双重检查锁定）用来做延迟初始化：第一次用到才创建，创建好之后每次获取都走无锁快路径，不用再进锁。

```java
public class Singleton {
    private static volatile Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {              // 第一次检查：无锁快路径
            synchronized (Singleton.class) {
                if (instance == null) {      // 第二次检查：持锁再确认
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

## 两次检查各管什么

- 第一次 `if`：已经创建过就直接返回，不用加锁，**图的是快**。
- 第二次 `if`：多个线程可能同时看到 `null` 挤进来，排队的线程拿到锁后再检查一次，发现别人已经创建了就不重复创建，**图的是对**。

## 已经加了 synchronized，为什么还要 volatile

**因为第一次检查在锁外，快路径的读没有加锁。**

`synchronized` 能保证可见性，前提是成对的：写线程解锁，读线程随后对同一把锁加锁，写线程在锁里做的事才对读线程可见。DCL 的快路径 `if (instance == null)` 没有加锁，也就没法和创建线程的解锁配对，所以 `synchronized` 的保护覆盖不到它。

再往下看，`new Singleton()` 在别人眼里不是一步完成的，概念上可以拆成三步：

1. 分配内存
2. 执行构造器，把字段赋值好
3. 把引用赋给 `instance`

没有同步约束时，JMM 允许另一个线程先看到第 3 步的结果：`instance != null`，但第 2 步的字段写入还没对它可见。于是它通过第一次检查直接返回，拿到的对象字段可能还是默认值（`0`、`null`），是个**半成品**。这是理解问题的模型，不是要求 JVM 一定按这三步执行。

## volatile 补的就是这个洞

给 `instance` 加上 `volatile`，引用赋值就变成了一个**安全发布点**：

- 写端：`instance = ...` 是 volatile 写，在它之前的写（构造器里的字段赋值）不会被重排到它后面，并且这些写 happens-before 这次 volatile 写。
- 读端：第一次检查是 volatile 读。如果读到了非 `null`，说明读到了那次 volatile 写；volatile 写 happens-before 这次读，于是构造器里的所有写入对它可见。

可以把它想成**发布和订阅**：volatile 写是“发布”，volatile 读是“订阅”。订阅到新引用，就同时订阅了发布之前的所有初始化结果。

## 三者分工

| 代码 | 管什么 | 去掉会怎样 |
|---|---|---|
| 第一次 `if` | 性能：初始化后不再加锁 | 每次获取都进锁，能用但慢 |
| `synchronized` + 第二次 `if` | 互斥：保证只 `new` 一次 | 多个线程都通过第一次检查，创建多个对象 |
| `volatile` | 安全发布：无锁读到非 `null` 时对象已初始化完整 | 可能读到半成品，或看不到构造写入 |

## 面试常追问

- **整个 `getInstance` 都加 `synchronized`，还需要 `volatile` 吗？** 不需要。每次读写都走同一把锁，解锁和加锁配对了，自然可见。DCL 加 volatile，是为了省掉初始化之后每次读都加锁的开销。
- **只加 `volatile`、去掉 `synchronized` 行不行？** 不行。`if (instance == null) { new ... }` 是“先检查再动作”，volatile 不保证这两步原子；两个线程可能都看到 `null`，各创建一个。**volatile 管发布，不管互斥。**
- **volatile 在这里是禁止重排还是保证可见性？** 两者是一体的：它约束了发布写和构造写入之间的重排，并通过 happens-before 让读方看到完整的初始化结果，本质是安全发布。
- **有没有不用 volatile 的写法？** 有：静态内部类 Holder、枚举，由 JVM 的类初始化机制保证唯一和安全发布；或者每次读取都加锁。

## 使用边界

DCL 解决的是初始化和安全发布，不能让单例内部所有可变状态自动线程安全。构造器也不能把 `this` 提前泄漏出去。简单场景优先用静态持有者或枚举，把唯一实例交给类初始化机制管理。

**一句话记住：** `synchronized` 保证“只生一个”，`volatile` 保证“生出来是完整的”；第一次 `if` 图快，第二次 `if` 图对，`volatile` 让快的这条路也安全。
