# ISR 与最低副本门槛

**ISR 包含 Leader，是动态同步副本集合，不要求每个瞬间字节完全一致。** Follower 长期未追上可被移出，追上并符合条件后再加入；被移出不等于被删除。

## all 不是只等 min 份

```text
副本数3，min.insync.replicas=2，acks=all
ISR={Leader,F1,F2}
C 已到 Leader、F1，F2 尚未追上
```

F2 仍在有效同步集合里，不能仅凭已有两份就成功确认。F2 追上，或正式移出后剩余集合完成复制且仍满足门槛，才可满足相应条件。

在 min=2 的例子中，ISR 只有一个时，all 无法正常成功确认；检查前后失败可能分别发生在追加前或追加后，所以错误也不保证记录没写进去。

## 请求确认与读取水位分开

min.insync.replicas 是有效最低门槛，配置要与副本数匹配。对 acks=all，它限制成功写入确认。

**Kafka 4.1 还在 ISR 低于有效门槛时停止 HW 推进。** 即使 acks=1 接受了本地追加，新增尾部也不能因此立即被消费者读取。不要把旧版本的水位行为不加区分地套过来。

常用副本数3、最低2，是在容灾与可用性之间取舍：少一份仍可推进，缺少足够同步副本时宁可停止成功确认。

如果 min=1 且 ISR 只剩 Leader，all 也可能只确认一份；它不天然等于多数派。

参考：[Broker 配置](https://kafka.apache.org/41/configuration/broker-configs/)、[4.1 分区水位实现](https://github.com/apache/kafka/blob/4.1.0/core/src/main/scala/kafka/cluster/Partition.scala)。
