# 拉取模型与 poll 循环

**客户端主动拉取；poll 返回记录；业务代码负责处理。三者不等同。**

## 同步处理模型

```java
while (true) {
    var records = consumer.poll(Duration.ofMillis(500));
    for (var record : records) {
        process(record);
    }
}
```

先处理完一批再 poll，是这种代码的选择，不是 Kafka 禁止异步处理。

## 拉取与缓冲

```text
Broker → 客户端拉取/缓冲 → poll 返回 → 业务处理 → 另行提交
```

一次 poll 不一定产生一次网络请求，也可能返回缓冲中已有记录。500 ms 是调用等待上限，不是固定间隔或业务处理时限。

| 参数 | 约束 |
| --- | --- |
| `max.poll.records` | 单次返回记录条数，不是字节量 |
| `fetch.max.bytes` / `max.partition.fetch.bytes` | 拉取响应字节预算，有首批次等例外 |
| `max.poll.interval.ms` | 两次 poll 的允许最大间隔 |

## 处理时间与背压

串行处理一批 500 条，每条 20 ms，约需 10 秒。若两次 poll 间隔超限，可能失去分区，而不是拉取请求本身超时。

可减小批量、优化下游；异步处理则需有界队列、按分区记录完成边界。使用 `pause()` 暂停取数时仍要持续 poll 维持组协作。

**KafkaConsumer 不是线程安全的。** 常规方案由一个线程操作 Consumer，工作线程处理业务并回传完成状态。
