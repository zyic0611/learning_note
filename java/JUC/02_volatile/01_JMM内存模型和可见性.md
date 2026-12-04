## JMM 是一套多线程语义规则

JMM（Java Memory Model）规定共享变量的读写、同步和重排序规则，不是 JVM 堆、栈的内存分区图。

“主内存、工作内存”可以帮助理解线程为什么可能读到旧值，但它们是抽象模型，不能直接等同于物理内存、CPU 缓存或寄存器。

## 用 happens-before 判断可见性

**如果 A happens-before B，A 的结果对 B 可见，相关执行顺序也受约束。** 它不是要求所有物理指令都严格按源码顺序执行。

常用关系包括：同一线程的程序顺序、对同一监视器的解锁先于后续加锁、volatile 写先于后续对同一变量的读，以及这些关系的传递性。

```java
// 初始 ready 为 false，且之后只由发布线程写一次 true
int value;
volatile boolean ready;

// 线程 A
value = 42;
ready = true;

// 线程 B
if (ready) {
    use(value); // 读到发布的 true 后，也能看到此前写入的 42
}
```

volatile 建立的是发布与读取之间的同步关系，不是“每次都绕过缓存读主存”。value 可以是普通字段，因为它的写入发生在发布动作之前，读取发生在观察到发布之后。

## 可见性不等于复合操作原子性

`volatile int count` 的单次读写有相应保证，但 `count++` 仍包含读、加一、写，多个线程会丢更新。需要原子类或锁。volatile 也不保证多个字段作为一个整体同时更新。
