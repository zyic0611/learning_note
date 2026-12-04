# KRaft 管元数据，不替每个分区运行 Raft

集群元数据包括 Topic、分区、副本位置、Leader 和 ISR；订单已支付之类才是业务消息。**Controller 共识与业务分区复制是两条链路。**

## Controller 怎样高可用

KRaft Controller quorum 用 Raft 复制元数据日志，选出一个 Active Controller。多数派提交元数据变更，Active 故障后重新选举。

Broker 与 Controller 是角色，可分开部署，也可由同一进程承担。多个 Controller 不是各管一组分区。Kafka 4.x 已移除 ZooKeeper 模式。

## 分区 Leader 故障后

```text
Broker失效 → Controller 选择新Leader、更新元数据
    → 客户端刷新Leader位置 → 恢复请求
```

传统干净选举使用符合条件的同步副本；启用 ELR 的版本还可有 ISR 外的安全候选。没有安全候选时，分区可能不可用。

允许非干净选举可以让落后且不满足安全条件的副本接任，以可用性换数据丢失风险。**ISR 外不自动等于非干净候选，必须结合选举规则。**

切换后通过日志历史与 Leader Epoch 等识别、修正分叉尾部。失去 Controller 多数派会阻碍元数据变更与选举，但不代表所有既有 Leader 上的读写都立刻停止。

参考：[ELR 选举规则](https://kafka.apache.org/41/operations/eligible-leader-replicas/)。
