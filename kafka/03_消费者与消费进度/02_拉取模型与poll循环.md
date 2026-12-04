# poll、处理与提交是三步

Kafka 客户端主动拉取并缓冲，poll 把记录交给业务，业务完成后再推进恢复位点。

```java
var records = consumer.poll(Duration.ofMillis(500));
for (var record : records) {
    process(record);
}
```

这个示例选择串行处理，不是 Kafka 禁止异步处理。一次 poll 也不必对应一次网络请求，可以返回已有缓冲记录；500 ms 是本次等待参数，不是固定调用间隔或业务耗时限制。

| 参数 | 控制什么 |
|---|---|
| max.poll.records | 单次交给应用的记录条数 |
| fetch.max.bytes / max.partition.fetch.bytes | 拉取字节预算，首个较大批次等有例外 |
| max.poll.interval.ms | 组协作中两次 poll 的允许间隔 |

500 条每条处理 20 ms，串行就约 10 秒。要与 poll 间隔预算比较，而不是只增加拉取量。

## 异步处理要有背压

通常一个线程操作 KafkaConsumer，工作线程处理业务，再把完成位置交回消费线程。队列要有界，并按分区记录连续完成边界，不能把“已派发”当成“已处理”。

需要暂停取数时可以 pause 分区，但仍要持续 poll 推进组协作。异步化减少阻塞，不会提高已饱和数据库的处理能力。
