## 线程池怎样接收任务

ThreadPoolExecutor 把执行线程、排队容量和过载处理集中管理，避免每个任务都临时创建线程。下面讨论平台线程池的常见策略。

| 参数 | 作用 |
|---|---|
| corePoolSize | worker 未达到它时，优先尝试创建线程执行任务，不代表构造时已创建 |
| maximumPoolSize | 队列无法接纳时，允许继续增加 worker 的上限 |
| keepAliveTime / unit | 允许超时退出的空闲 worker 等待多久 |
| workQueue | 任务排队方式与容量 |
| threadFactory | 创建线程，可配置名称、异常处理等 |
| handler | 无法接纳任务或已关闭时的拒绝策略 |

默认核心线程空闲不超时，其他线程可能超时退出；`allowCoreThreadTimeOut(true)` 且 keepAliveTime 大于 0 时，核心线程也允许超时。线程不是永久固定为“核心”或“临时”的两种身份。

## 先建核心线程，再排队，再扩线程

核心数 2、最大数 5、队列容量 10。假设前面的任务都未完成，连续提交 15 个任务：

- 1、2 尝试创建 worker 直接执行。
- 3～12 排队。
- 队列满后，13～15 可以成为新 worker 的首个任务。

所以后来提交的任务可能比队列中的更早启动。提交流程还会重新检查线程池状态，不能把它当成严格执行顺序保证。

无界队列通常一直能接纳任务，maximumPoolSize 就很难在正常提交路径上起作用。这是配置时最容易忽略的关系。

## 四种内置拒绝策略

| 策略 | 行为与边界 |
|---|---|
| AbortPolicy | 抛 RejectedExecutionException，让调用方明确感知提交失败 |
| CallerRunsPolicy | 未关闭时由提交线程执行，提供反压；已关闭时会丢弃 |
| DiscardPolicy | 静默丢弃新任务 |
| DiscardOldestPolicy | 未关闭时移除队列头再尝试提交；队列头不一定是业务上最旧的任务 |

CallerRuns 会占用请求线程或事件循环，还可能在调用方持锁时执行任务，不能视为无条件可靠兜底。静默丢弃通过 submit 包装的 FutureTask 时，返回的 Future 还可能一直不完成，调用方 get 持续等待。

需要明确失败的任务，应设计可观察的拒绝、重试或补偿流程；“提交给线程池”本身不保证持久化和最终执行。

## 常见队列

- ArrayBlockingQueue：有界数组队列，必须指定容量。
- LinkedBlockingQueue：链表队列，默认容量 Integer.MAX_VALUE，通常应显式设限。
- SynchronousQueue：没有存储容量，直接交接；线程池通常用非阻塞 offer，交接失败后尝试扩 worker 或拒绝。
- ScheduledThreadPoolExecutor 的 DelayedWorkQueue：按延迟调度任务，通常无界，需要另外控制任务量。

容量、并发数和拒绝策略要一起选。执行 CPU 计算与等待外部 I/O 的任务特征不同，还应关注连接池等下游限制，不能只看线程数量。

线程池关闭与 ctl 状态打包机制见 [线程池的状态](线程池的状态.md)。
