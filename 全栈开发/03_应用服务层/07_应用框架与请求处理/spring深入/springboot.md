Spring Boot 建立在 Spring 之上，用依赖约定、自动配置和启动能力减少应用的手工组装。

它不是把所有组件固定打包在一起。自动配置会结合依赖、已有 Bean 和属性决定是否启用；开发者自己的配置也可以替代相应默认配置。

## 常见 Servlet Web 应用的分工

```text
Spring Boot：组织配置与启动
  ├─ Spring：创建和管理 Bean
  ├─ Spring MVC：把 HTTP 请求映射到 Controller
  └─ Tomcat 等 Servlet 容器：接收连接、解析 HTTP、调用 Servlet
```

例如选用常见的 Spring MVC Web Starter 时，可以启动内嵌 Tomcat。也可以换其他容器、部署到外部容器，或者使用 WebFlux；普通后台任务更不必启动 Web 容器。

因此 `客户端 → Tomcat → DispatcherServlet → Controller → Service` 是一种常见请求路径，**不是所有 Spring Boot 应用的固定结构。**
