## 主动轮询

一种直观做法是每个连接分配一个线程，等待或反复检查是否有数据。连接多了，线程内存和调度开销都很大；如果忙轮询，还会浪费 CPU。

## 反应器思想

给每一个连接安装一个呼叫器。 线程不用逐个忙轮询连接。只有连接的事件发生 线程才根据不同的事件被动做出 react。

本质上就是： 基于事件驱动的响应机制  把主动等待变成了被动通知。

## 伪代码

```java
// 1. 这是一个永不停止的循环 (这就是 Reactor 线程)
while (true) {
    // 2. 阻塞在这里，等待多路复用器 (epoll) 告诉我有事件发生
    List<Event> events = epoll.waitForEvents();

    // 3. 一旦有事件，就开始分发 (Dispatch)
    for (Event event : events) {
        if (event.type == "新连接入场") {
            Acceptor.handle(event); // 叫接待员去迎客
        }
        else if (event.type == "客户端发来数据 (可读)") {
            ReadHandler.handle(event); // 叫读数据的处理器去干活
        }
        else if (event.type == "可以给客户端发数据了 (可写)") {
            WriteHandler.handle(event); // 叫写数据的处理器去干活
        }
    }
}
```

多路复用器负责等待就绪事件，事件循环负责分发，处理器完成对应工作。**Reactor 的关键是事件驱动与分发，循环只是承载方式。**

## 文件事件处理器

redis基于reactor模式开发了网络事件处理器 叫做文件事件处理器。

经典模型中，主线程通过 I/O 多路复用监听多个 socket。Redis 6.0 引入可选的 I/O 线程后，普通命令执行仍由主线程串行完成。

四个核心组件：

1.多个socket连接

2.io多路复用程序 监听多个socket

3.文件事件分发器：路由功能 接受多路复用程序传来的socket 根据socket的事件类型 调用对应的事件处理器

4.事件处理器：处理对应的事件
