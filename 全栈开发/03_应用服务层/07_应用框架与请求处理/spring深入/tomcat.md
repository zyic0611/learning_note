Tomcat 是 Servlet 容器，也可以提供 HTTP 接入。常见的内嵌部署中，它监听端口，把 HTTP 请求交给 Servlet；Spring MVC 的 DispatcherServlet 就在这条链上。

```text
浏览器 → TCP 字节流 → Tomcat 解析 HTTP
      → HttpServletRequest → Servlet / Spring MVC
      → HttpServletResponse → 编码并写回
```

## 协议栈与容器怎样分工

跨机器数据先由网卡、驱动与内核协议栈处理，再供应用从 Socket 读取。**链路帧、IP 和 TCP 的处理主要在操作系统中，不是 Tomcat 自己逐层拆这些头。**

Tomcat 处理应用层 HTTP，包括方法、路径、Header 和 Body，并构造请求对象。以 HTTP/1.1 为例，报文有可读的请求行和头部，Body 也可以是二进制；不是“先拿到完整文本，再变成字节”两种独立协议形式。

访问 localhost 通常走回环接口，不经过物理网卡，但仍涉及本机协议栈与两个进程的 Socket。

## 与 Spring Boot 的关系

Spring Boot 可以自动配置、启动内嵌 Tomcat，Tomcat 真正承担监听与 Servlet 容器职责；Spring Boot 也可以选择其他运行方式。

接收连接的线程、I/O 与业务执行如何安排，要看连接器和配置。不能把一次 HTTP 请求等同于创建一个永久专用线程。
