# Learning Note · 后端与 AI 工程学习笔记

> 这不是一套教程，而是我个人的推演稿。
>
> 每个技术点拆成「为什么需要它 → 它怎么工作 → 它在什么条件下失效」，再用链路把它们串起来。结论会随理解加深不断被推翻和重写，笔记的价值不在答案，而在推导过程。

- **485 篇** Markdown，Obsidian 维护，按主题分目录、按编号排顺序
- **23 个主题目录**，收敛为四条主线 + 一层实战输出
- **面向两类读者**：想系统补齐后端基础的人，想从零理解 Agent 与 RAG 工程的人

---

## 一分钟看懂仓库

```
learning_note/
├── 计算机基础      操作系统 · 计算机网络 · Linux · Git
├── 语言与运行时    Java：basic / Collections / JUC / JVM
├── 存储与消息      MySQL · Redis · RabbitMQ · Kafka · Elasticsearch
├── 分布式与微服务  请求全链路 · RPC 治理 · 连接与协议 · Netty · Spring · 鉴权
├── AI 应用工程     LLM · Agent · RAG · Python 服务化 · AI 研发流程
├── 实战与输出      情景实战面经 · 系统设计 · 手撕算法
└── 项目与简历      环卫招标 NL2SQL Agent · 简历素材
```

---

## 模块地图

| 主线 | 模块 | 篇数 | 我在这里解决什么问题 |
| --- | --- | --- | --- |
| 计算机基础 | [操作系统](操作系统) | 21 | CPU 与进程线程、虚拟内存、文件与网络 I/O、持久化、零拷贝 |
| 计算机基础 | [计算机网络](计算机网络) | 21 | TCP 握手/挥手/可靠传输、HTTP 与 TLS、DNS、NAT、ARP、跨域 |
| 计算机基础 | [linux](linux) / [git](git) | 2 | 常用指令与版本控制的基本盘 |
| Java 与运行时 | [java](java) | 83 | 语言语义、集合、并发、JVM：从 `volatile` 到 G1/ZGC |
| 存储与消息 | [mysql](mysql) | 42 | B+ 树、索引、MVCC、锁、日志、主从与分库分表 |
| 存储与消息 | [redis](redis) | 38 | 数据结构、线程模型、持久化、集群、分布式锁、缓存三问 |
| 存储与消息 | [rabbitmq](rabbitmq) | 27 | AMQP 模型、Exchange 路由、可靠性投递、削峰、消费语义 |
| 存储与消息 | [kafka](kafka/00_核心模型与整体架构/01_分区日志.md) | 24 | 分区日志、生产者 acks、消费组与 Offset、ISR/HW、事务边界 |
| 存储与消息 | [es](es) | 3 | 分布式读写原理、mapping 与分词、与 MySQL 的数据一致性 |
| 分布式与微服务 | [微服务](微服务) | 76 | 一个请求从 DNS 到 RPC 的全链路，以及 RPC 的治理与稳定性 |
| 分布式与微服务 | [springboot生态](springboot生态) | 10 | IoC/AOP、Bean 生命周期、循环依赖、事务失效、自动装配、Security |
| 分布式与微服务 | [鉴权体系](鉴权体系) | 5 | session / token / JWT / cookie 的边界，RBAC 权限模型 |
| AI 应用工程 | [agent](agent) | 67 | Agent 心智模型、工具、记忆、编排、多 Agent、评测观测 |
| AI 应用工程 | [rag](rag) | 20 | 文档解析、chunk、索引、召回、后处理、评估 |
| AI 应用工程 | [python](python) | 10 | FastAPI、LangGraph 状态、SSE/流式响应、异步、RAG 工程链路 |
| AI 应用工程 | [LLM](LLM) | 6 | 幻觉、选型、超时/重试/限流的稳定调用 |
| AI 应用工程 | [ai开发](ai开发) | 1 | SDD / ERD / SDT：AI 研发的流程治理 |
| 实战与输出 | [情景实战面经](情景实战面经) | 21 | CPU 飙升、FullGC、OOM、IO 打满、锁等待、超时、慢查询等故障推演 |
| 实战与输出 | [个人项目](个人项目) | 6 | 环卫招标 NL2SQL Agent：双路召回、联表补全、追问快路径、SQL 校验 |
| 实战与输出 | [手撕算法](手撕算法) | 3 | 二分、字符串、集合 API 的肌肉记忆 |
| 实战与输出 | [系统设计](系统设计) | 1 | 电商秒杀：限流、库存、异步化的综合演练 |
| 实战与输出 | [简历搭建](简历搭建) | 1 | 把项目经验压缩成可被追问的表述 |

---

## 四条主线

### 1. Java 与运行时

不是背 API，而是沿着「字节码 → 内存布局 → 并发语义 → 回收」一路往下。

- 语言层：值传递、泛型擦除、`String` 不可变、异常与设计模式
- 并发层：JMM 可见性 → 指令重排与内存屏障 → MESI → `CAS`/`AQS` → 锁升级 → `ThreadLocal` → 线程池
- 运行时层：类加载与双亲委派 → 对象内存模型 → 可达性分析 → 分代收集 → CMS/G1/ZGC

入口：[Java 宏观认识](java/basic/宏观认识.md)、[JMM 内存模型和可见性](java/JUC/02_volatile/01_JMM内存模型和可见性.md)、[JVM 整体架构](java/JVM/01_基础结构/01_JVM整体架构.md)

### 2. 存储与消息

先看单机存储怎么撑住读写，再看多机怎么保持一致与可用，最后看消息系统怎么在不可靠的网络上做可靠投递。

- **MySQL**：数据页与行格式 → B+ 树与索引 → 最左匹配/索引失效 → MVCC 与锁 → redo/undo/binlog → 主从延迟/分库分表
- **Redis**：SDS/ZipList/QuickList/SkipList → Reactor 与 IO 多路复用 → RDB/AOF → 哨兵/分片 → 分布式锁 → 穿透/击穿/雪崩/双写一致
- **RabbitMQ**：AMQP 模型 → Exchange 路由 → 生产/Broker/消费三段防丢 → TTL/死信/延迟队列 → 幂等消费
- **Kafka**：分区日志 → 生产者 acks/重试/幂等 → 消费组/Offset/Rebalance → ISR/HW/LEO → 事务与双写边界 → 积压/顺序/回放推演
- **ES**：index/mapping/analyzer → 分布式读写 → 与 MySQL 的一致性取舍

入口：[Kafka 分区日志](kafka/00_核心模型与整体架构/01_分区日志.md)、[MySQL 整体架构](mysql/00_基础与架构层/01_MySQL整体架构.md)、[Redis 线程模型](redis/03_线程模型和执行原理/03_线程模型.md)

### 3. 分布式与微服务

把「一次用户请求」和「一次服务间调用」分开看，前者是南北流量，后者是东西流量。

- 南北流量：DNS → LVS → Nginx/OpenResty/WAF → API 网关 → RPC
- 东西流量：服务发现、负载均衡、超时、重试、熔断、限流、降级
- 连接层：TCP keepalive、半开与假死、连接池耗尽、HTTP 与 REST 的边界
- 通信底座：Netty 的 Reactor 变体、零拷贝、责任链
- 应用框架：Spring 的 IoC/AOP、Bean 生命周期、循环依赖、事务失效、自动装配
- 身份与权限：cookie / session / token / JWT 的取舍，RBAC 模型

入口：[用户请求全链路](微服务/用户请求全链路/定义.md)、[RPC 定义](微服务/RPC/定义.md)、[API 网关架构](微服务/API网关/架构.md)

### 4. AI 应用工程

核心判断：**不确定的语义决策交给 Model，确定的状态、权限、执行与终止交给 Runtime。**

- Agent 基础：从 L0 确定性代码逐级长到 L5 Multi-Agent，只为真实问题增加结构
- 上下文：消息结构、指令与事实的冲突、Prompt、Context Engineering、结构化输出
- 工具：Tool Call 闭环、工具定义、协议、Runtime 校验、多工具协作
- 记忆与编排：写入/召回/存储架构，Workflow/Subflow/Checkpoint/失败处理
- 工程化真问题：长任务跑偏、多步任务失败、工具调用不可靠、记忆污染、上下文取舍
- 评测与观测：三层观测对象（Model/Tool/Runtime）、四层观测层级、各类 Span、metric 与故障归因
- RAG：PDF/代码/表格解析 → chunk 策略 → 索引与向量检索 → 召回后处理 → 评估与调优
- 服务化：FastAPI 异步、LangGraph 状态、SSE 流式响应
- 研发治理：SDD 总框架下用 ERD 做前置设计约束、用 SDT 做后置验证闭环

入口：[Agent 系统心智模型](agent/基础/0_Agent系统心智模型.md)、[上下文管理策略](agent/PiAgent/上下文管理策略.md)、[RAG 基本概念](rag/面经/基本概念.md)

---

## 推荐学习路径

| 方向 | 顺序 | 目标 |
| --- | --- | --- |
| **后端基础补齐** | java/basic → Collections → JUC → JVM → mysql → redis → rabbitmq → 微服务 → 系统设计 | 能独立解释一个请求从入口到落库的完整链路 |
| **消息可靠性专项** | rabbitmq/可靠性投递 → kafka/02 生产者 → kafka/03 消费进度 → kafka/04 副本复制 → kafka/05 一致性边界 → kafka/06 问题推演 | 能说清「消息没丢/没重/有序」各自依赖什么条件 |
| **AI 工程入门** | LLM 稳定调用 → rag → agent/基础 → agent/工程化 → agent/评测与观测 → python | 能设计并评估一个可用的 Agent/RAG 系统 |
| **故障排查训练** | 情景实战面经（CPU/内存/IO/锁/超时）+ 对应中间件章节 | 面对线上现象时，有从指标到根因的排查顺序 |
| **面试冲刺** | 各模块编号文档 + 情景实战面经 + 手撕算法 + 简历搭建 | 用链路和边界回答问题，而不是背结论 |

---

## 每篇笔记的写法

1. **问题从哪来**：先说明这个机制要解决什么现实约束，不解决会怎样。
2. **机制怎么走**：用链路、状态机或数据结构图讲清执行顺序。
3. **边界在哪**：什么情况下会失效、退化、放大，例如索引失效、锁退化、缓存击穿。
4. **横向对比**：同类方案的取舍，例如 `CAS` vs 锁、`CopyOnWrite` vs `ConcurrentHashMap`、G1 vs ZGC、Kafka vs RabbitMQ。
5. **落到排查**：把机制映射回可观测指标和命令。

目录和文件普遍用 `01_`、`02_` 前缀编号，**编号就是建议的阅读顺序**；同一主题内先基础、再底层、最后架构与实战。Kafka 从 [分区日志](kafka/00_核心模型与整体架构/01_分区日志.md) 建立整体模型。

---

## 快速入口

- 想先感受风格：[Agent 系统心智模型](agent/基础/0_Agent系统心智模型.md)
- 想理解一次请求：[用户请求全链路](微服务/用户请求全链路/定义.md)
- 想搞懂 MySQL 索引：[B+ 树的深入分析](mysql/03_InnoDb/06_B+树的深入分析.md)
- 想搞懂 Redis 为什么快：[线程模型](redis/03_线程模型和执行原理/03_线程模型.md)
- 想搞懂 Kafka 可靠性：[ISR 与 min.insync.replicas](kafka/04_副本复制与高可用/02_ISR与min.insync.replicas.md)
- 想看真实故障怎么推：[CPU 飙升](情景实战面经/CPU飙升.md)、[频繁 FullGC](情景实战面经/频繁FullGC.md)
- 想看项目怎么落地：[环卫招标智能体](个人项目/环卫招标智能体/00_项目业务与整体流程.md)

---

## 使用说明

- 用 Obsidian 打开本仓库即可获得完整的双链与目录体验；直接读 Markdown 也不影响理解。
- 笔记是个人视角，**不保证覆盖全部分支**，但尽量给出可验证的机制和取舍。
- 部分早期目录仍保留旧编号与散落文件，阅读时以「主线 → 模块 → 编号」为准。
- 旧结论可能被新理解覆盖，以最新提交为准。欢迎提 Issue 讨论，或直接指出我哪里想错了。

> 我的学习方式：先把系统跑通，再回头补原理；先把链路画出来，再抠细节。
> 如果你也在搭自己的知识体系，希望这个仓库的结构能给你一点参考。

GitHub: [zyic0611/learning_note](https://github.com/zyic0611/learning_note)
