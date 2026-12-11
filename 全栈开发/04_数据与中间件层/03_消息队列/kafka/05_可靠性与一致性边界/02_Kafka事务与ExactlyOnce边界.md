# Kafka 事务与 Exactly Once 边界

**Kafka 事务原子绑定“输出消息 + 输入消费组 Offset”，不绑定应用所有业务行为。**

## 应用同时读与写

```text
Topic A：订单金额 100 元，Offset=5
→ 应用作为 Consumer 读取、计算税额
→ 应用作为 Producer 写 Topic B：税额 10 元
→ 将 A 的下一位置 6 加入同一事务
```

Topic 是存储集合，不是消费者。A、B 必须处于同一 Kafka 集群，才能使用这种跨分区事务绑定。

## 原子提交什么

| 事务结果 | B 的本次输出 | A 的组进度 |
| --- | --- | --- |
| 提交 | 对 read_committed 下游可见 | 推进到 6 |
| 中止 | 对 read_committed 下游不可见 | 不推进，允许重读 5 |

输出可能先物理追加；回滚不要求物理删掉，而是通过事务标记与隔离读取屏蔽。`read_uncommitted` 下游不享受这套可见性保证。

## 调用顺序

```text
配置稳定的 transactional.id → initTransactions()
poll 输入 → beginTransaction()
→ send 输出
→ sendOffsetsToTransaction(安全下一位置, 消费组元数据)
→ commitTransaction()
```

输入关闭自动提交，Offset 不能另行普通提交。失败按错误类型中止/恢复；读取位置已前进，中止后需正确重置或重建消费，不能直接跳过失败输入。

## 协调与恢复

Transaction Coordinator 位于 Broker，利用内部 `__transaction_state` 记录事务状态，协调参与分区的提交/中止标记。

提交决定已持久成立时，应用宕机后仍可完成提交；响应超时不证明事务失败。未完成事务可最终被中止。

稳定 `transactional.id` 和 Epoch 用于恢复并隔离旧生产者，防止旧实例继续提交。不同并行任务实例不能随意共用同一事务身份。

## 外部副作用不在事务内

```text
MySQL 扣款成功 → Kafka 事务中止 → 输入重读 → 再次尝试扣款
```

纯计算可以重算；外部扣款必须业务幂等。Exactly Once 指有效 Kafka 处理结果，不是处理代码只执行一次，也不提供跨任意外部系统的原子性。
