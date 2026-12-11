# KRaft 与 Leader 故障切换

**分区 Leader 管消息；Active Controller 管整个集群的组织信息。**

## 元数据是什么

```text
orders 有 P0、P1
P0 副本位于 Broker 1、2、3
P0 Leader = Broker 1；ISR = {1,2}
```

这些是元数据；“订单 A 已支付”是业务消息。Kafka 集群是共同提供服务的一组节点，承载多个 Topic 和分区。

## 多 Controller，单 Active

```text
Controller 1：Active
Controller 2：Follower
Controller 3：Follower
```

Controller quorum 通过 Raft 复制元数据日志，选出 Active。它们共同管理同一集群，不各自分管不同分区。

元数据更新依赖 Controller quorum 的多数派；Active 故障后选出新 Active。Controller 与 Broker 是角色，可分离，也可由同一进程承担。

## 分区 Leader 切换

```text
承载 P0 Leader 的 Broker 失效
→ Active Controller 协调新 Leader
→ 元数据更新
→ 客户端刷新位置，转向新 Leader
```

基础 ISR 模型中，干净选举从存活且符合条件的 ISR 副本中选择；无安全候选时分区可能不可用。

允许非干净选举可让落后副本接任，恢复可用性但可能丢失已确认数据。启用 ELR 的版本会增加安全候选规则，不能把所有 ISR 外候选一概视为非干净。

## 类比与区别

Redis 哨兵类比可用于理解故障检测与选主；Controller 还管理 Topic、分区、配置和副本元数据。

**KRaft 是元数据共识；业务分区是 Leader/Follower 复制。不是每个业务分区都直接运行 Controller 的 Raft。**
