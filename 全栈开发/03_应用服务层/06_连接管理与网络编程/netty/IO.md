Java 网络编程里，BIO 通常指阻塞 Socket / Stream，NIO 通常指用 Channel、Buffer 和 Selector 组织非阻塞、多路复用处理。

## 为什么不想每条连接都占一个线程

阻塞 read 在数据没准备好时会等待。一个连接一个平台线程的传统模型，在大量空闲连接下会占线程栈和调度资源。

NIO 可以把 SocketChannel 设为非阻塞，暂时没数据时 read 返回 0；再用 Selector 集中等待就绪事件，优先处理有事可做的连接。**非阻塞是读取方式，Selector 是等待与调度方式，不能混成忙轮询。**

## 三个组件怎样配合

- **Channel**：读写端点。SocketChannel 对应一个连接；ServerSocketChannel 用于监听和接收连接。
- **Buffer**：承载读写的字节，通过 position、limit 等描述可读写区域。不是天然“按块就比流快”。
- **Selector**：Java 的就绪选择器，通常借助操作系统的多路复用能力实现，例如 epoll。它本身不是一个内核对象的同义词。

Selector 可以阻塞等事件；事件到了，线程仍要调用 read / write，处理部分读取、部分写入、EOF 和错误。

BIO 使用输入、输出流，NIO 用双向 SocketChannel，这是 API 形式不同。**TCP 在两种 API 下都可以全双工，BIO 不是半双工。**

底层语义见 [同步异步与阻塞非阻塞](../../../../操作系统/05_网络IO/同步异步-阻塞非阻塞.md)。
