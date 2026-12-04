Spring MVC 是基于 Servlet 的 Web 框架，把 HTTP 请求映射到 Controller 方法，再组织响应。

Tomcat 等容器接收连接、解析 HTTP、构造 Servlet 请求对象；Spring MVC 负责应用路由、参数绑定、方法调用和响应转换。

```text
容器 → DispatcherServlet
     → HandlerMapping 找到处理方法
     → HandlerAdapter 组织参数并调用 Controller
     → 返回值处理 / 消息转换 → HTTP 响应
```

## 注解在表达什么

```java
@RestController
@RequestMapping("/user")
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.getUser(id);
    }
}
```

`GET /user/123` 匹配到 getUser，路径参数绑定为 id。服务端进程的 IP、端口寻址在前面的连接与容器接入阶段，HandlerMapping 主要处理应用路由条件。

`@RestController` 组合了 `@Controller` 和 `@ResponseBody`。后者表示将返回值写入响应体，**不固定等于 JSON**；实际由返回类型、内容协商与消息转换器决定。

Controller 是业务入口，复杂业务通常交给 Service。Spring MVC 组织 HTTP 请求处理，并不代替业务规则或数据库事务。
