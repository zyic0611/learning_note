# 读取位置与恢复位点

**position 是客户端下一读取位置，committed 是组保存的恢复位置。** 提交位置 N 表示恢复时从 N 开始，不是表示 N 这条已处理。

```text
committed=10
poll 返回 10～19 → position=20，committed 仍是10
全部处理完成 → 提交20
```

组位点保存在内部 Topic `__consumer_offsets`。未提交时继续 poll，通常仍从 position 读后续数据，不会自动把上一批重投。

## 提交只能跨过已完成的记录

10、11 成功，12 失败，13～19 成功，安全边界仍是 12。不能提交 20，把失败的 12 跳过去。

```java
consumer.commitSync(Map.of(
    new TopicPartition("orders", 0), new OffsetAndMetadata(12)
));
```

如果 12 已被可靠转入补偿流程，才能按对应协议推进。并行处理时，也必须按每个分区维护连续完成边界。

没有有效组位点或位点已超出保留范围时，auto.offset.reset 才决定起点；earliest 指当前保留的最早位置。seek 改本地读取位置，不自动改变 committed。

## 自动、手动与同步、异步

自动提交不理解业务是否完成。手动提交先关闭 enable.auto.commit，再由业务选择安全位置；同步与异步只决定如何等待提交结果。

| 调用 | 行为 |
|---|---|
| commitSync | 等提交完成，成功返回或抛异常 |
| commitAsync | 不等响应，由客户端执行回调通知结果 |

无参提交使用当前消费位置，只适合对应记录都已完成的情况。部分完成用显式分区位点。

异步请求与回调按调用顺序处理，回调不是 Broker 直接执行 Java 函数，也不保证另起线程。后续 commitSync 返回前，会完成此前相应异步提交及回调，但完成不保证成功，同步提交自身也可能失败。

## 业务成功，提交失败怎么办

**处理提交失败，不要因此主动重做已成功的业务。** 仍拥有分区时，可以有限重试或后续提交最新安全位置；已失去分区则停止盲目补交。

旧位点 20 失败、30 已成功，应用再重新提交旧的 20，可能让恢复位置倒退。不要把过期提交快照无限重发。

提交响应丢失时，Broker 可能已经保存；提交前宕机或 Rebalance 又可能重读已完成消息。通常先处理、后提交，以业务幂等保护重放。先提交再处理，则可能跳过未完成业务。

参考：[Consumer API](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)。
