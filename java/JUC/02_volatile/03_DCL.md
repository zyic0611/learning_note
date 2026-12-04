DCL（Double-Checked Locking，双重检查锁定）用于延迟初始化：初始化时加锁，初始化完成后走无锁读取路径。

```java
public class Singleton {
    private static volatile Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) { // 已初始化时避免再进入同步块
            synchronized (Singleton.class) {
                if (instance == null) { // 排队期间别人可能已经创建
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

## 两次检查分别解决什么

第一次检查减少重复加锁。两个线程可能同时看到 null，所以进入锁以后还要再检查一次，避免排队线程重复创建。

## 已经加 synchronized，为什么还要 volatile

**读取路径没有都使用同一把锁。** synchronized 的安全发布关系依赖读方也获取该监视器，而第一次检查不在同步块中，所以不能只靠写方加锁保证这条路径。

可以把对象创建概念上拆成分配内存、初始化字段、发布引用。没有正确同步时，其他线程可能观察到非 null 的引用，却没有观察到完整初始化的状态。“1 → 3 → 2”是解释这种现象的模型，不是要求 JVM 一定按三条指令执行。

volatile 写发布引用，读方通过 volatile 读观察到它后，也能看到发布前的初始化写入。这同时约束了有害重排序和可见性。

## 使用边界

DCL 解决初始化和安全发布，不能让单例内部所有可变状态自动线程安全。构造器也不能把 this 提前泄漏出去。简单场景可以用静态持有者或枚举，交给类初始化机制管理唯一实例。
