List 是有序、允许重复的序列。Redis 3.2 起主要用 quicklist，将双向链表与紧凑存储结合；7.0 起 quicklist 节点中的 ziplist 换为 listpack，7.2 起小 List 还可以直接用 listpack。**两端单元素操作通常为 O(1)，范围读取的成本取决于位置和元素数量。**

## 命令

入队：

`LPUSH key value1 value2` 从左侧头部插入

`RPUSH key value1 value2` 从右侧塞入

出队

`LPOP key` 从左侧弹出并返回

`RPOP key` 从右侧弹出并返回

范围查看

`LRANGE key start stop`  获取指定范围的元素

lrange key 0 -1 会返回所有元素 危险命令 数据多时会阻塞

## 消息队列

生产者发送消息:

`LPUSH queue_name message_json`

消费者处理消息

写一个死循环 不断执行`RPOP queue_name` 把任务从右边拿出来处理

先进先出 FIFO队列

## 阻塞读取

消费者有问题 死循环不断执行RPOP 当队列为空的时候 不断返回null 这叫 **CPU空转** 浪费cpu算力 对redis造成大量无效请求。

使用阻塞弹出 Blocking POP

命令 `BRPOP queue_name timeout`

如果timeout设置为0 代表无限期等待。

队列没有数据时，Redis 挂起该客户端的阻塞请求，避免应用不断轮询。**等待的是客户端连接，不是 Redis 主线程**；连接本身仍占用资源。

一旦有生产者LPUSH 则redis唤醒挂起的连接。

`LPUSH + BRPOP` 能实现简单的阻塞队列。是否适合作为业务消息队列，还要看下面的可靠性要求。

## 用 List 做消息队列的边界

### 没有确认机制 ACK

消费者发送brpop redis就从list里弹出消息。

如果消息正在发送到服务端 比如springboot的时候 服务器宕机

消息已经从 List 移除，若没有额外记录，就无法确认是否处理成功。

RabbitMQ 在手动 ACK 模式下，收到确认后才移除消息；消费者连接断开且消息未确认时可以重新入队。List 若要类似能力，需要用 `BLMOVE` 等命令把消息转到处理中列表，再自行实现确认和恢复；也可以考虑 Stream 的消费组。

### 缺少死信队列和重试机制

redis list:

如果消费者用BRPOP 拿到了一个格式错误无法处理的消息 如果不做特殊处理 消息就抛出异常 丢失了 如果业务代码写了一个catch并且重新LPUSH机制 又会重新被消费 不断报错 系统陷入死循环

RabbitMQ 可以配置重试和死信交换机（DLX），把无法处理的消息转入死信队列。重试次数和告警需要配置，不是默认重试 3～5 次就自动完成。

### 缺少广播模式

redislist:

一个m被BRPOP出来后 只能由一个消费者拥有

rabbitmq:

引入Exchange概念 一个消息给交换机 可以复制并分发给不同的队列 让三个消费者并发消费。 这叫发布订阅模式 (Pub&Sub)
