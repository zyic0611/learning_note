# Kafka 事务原子提交什么

**同一 Kafka 集群内，把输出记录与输入消费组位点放进同一事务。** MySQL、HTTP、邮件等外部副作用不自动加入。

```text
读取 Topic A 的 Offset=5，金额100
计算税额 → 写 Topic B 的结果10
把 A 的下一恢复位置6加入事务
提交事务
```

提交时，输出与组位点按同一事务的结果生效，输出达到相应读取边界后对 read_committed 下游可见；中止则隔离输出、不推进位点，允许重读计算。记录可以已经物理追加，中止不要求把它立即删掉。

事务提交不提供跨分区某一瞬间的全局读取快照，不能把最终一致的事务结果理解成所有分区同时可见。

## 调用链路与读取条件

```text
initTransactions → beginTransaction → send 输出
    → sendOffsetsToTransaction(安全下一位置, 消费组元数据)
    → commitTransaction
```

输入关闭自动提交，不再另行普通提交这份位点；处理事务输入、读取事务结果时应使用合适的 read_committed 隔离。

中止不会自动回滚 Consumer 的本地读取位置，重试要恢复相应输入。提交响应超时也不证明事务失败，按 API 错误类型恢复，不能一律重新执行外部副作用。

## 协调器与旧实例隔离

Transaction Coordinator 通过 `__transaction_state` 记录状态，协调各参与分区写提交或中止标记；宕机后可依据决定继续恢复。

逻辑 Producer 通常使用稳定的 transactional.id，并与并行实例区分。Epoch 等状态帮助新实例隔离旧 Producer，防止旧实例继续写入或提交。

**恰好一次 Kafka 结果，不等于跨系统恰好一次。** MySQL 扣款成功后 Kafka 事务中止，输入重读仍可能再次扣款，数据库侧必须自行防重。
