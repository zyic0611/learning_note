IDE 的运行配置是在描述：用哪些参数、环境和目录启动 Java 进程。要区分程序参数与 JVM 参数。

| 配置项 | 传给谁 | 例子与用途 |
|---|---|---|
| Active profiles | Spring 环境 | 激活 dev 等 Profile，选择相应配置 |
| Program arguments | main 的 args | `--server.port=8081`，Spring Boot 默认可作为命令行属性 |
| Environment variables | 进程环境 | `SPRING_PROFILES_ACTIVE=dev`，也可通过 System.getenv 读取 |
| VM options | JVM | `-Xmx512m` 控制堆，`-Dserver.port=8081` 设置系统属性 |
| Working directory | 进程工作目录 | 决定普通相对文件路径从哪里解析 |

环境变量既可以供 Java 直接读取，也可以进入 Spring 的配置属性解析，不是只有调用 System.getenv 才有用。

Spring Boot 默认命令行属性通常能覆盖配置文件中的同名属性，但完整优先级涉及多种属性源，不宜简单写成“启动参数总是最高”。

工作目录中的 `$PROJECT_DIR$` 是 IntelliJ 等 IDE 的宏，不是 Java 自动识别的语法。启动后才更新的动态配置，则属于配置中心与应用刷新机制。
