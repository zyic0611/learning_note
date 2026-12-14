# KRaft 与 Leader 故障切换

分区 Leader 负责一条日志的读写，但整个 Kafka 集群还需要知道：有哪些 Topic，分区放在哪些 Broker，哪些节点可用，故障后由谁接任。

这些组织信息由 Controller 管理。**KRaft 让多个 Controller 通过 Raft 复制元数据日志，保持一致的集群管理状态；业务分区仍有自己的 Leader/Follower 复制链路。**

## 元数据是什么

以订单 Topic 为例：

```text
orders 有 P0、P1
P0 副本位于 Broker 1、2、3
P0 Leader = Broker 1；ISR = {1,2}
```

这些描述数据的位置和角色，是元数据；“订单 A 已支付”则是分区日志里的业务消息。两类数据由不同的日志和角色管理。

## 多 Controller，单 Active

```text
Controller 1：Active
Controller 2：Follower
Controller 3：Follower
```

多个 Controller 组成一个共同管理同一集群的集合，通过 Raft 选出当前 Active Controller。它负责协调集群元数据变化，其他 Controller 复制元数据日志，准备在故障后接任；不是每个 Controller 各管一部分业务分区。

元数据变化需要 Controller 集合的多数派确认。这样 Active 故障后，新 Active 可以基于已经达成一致的元数据继续管理，而不是从一份任意落后的状态重新开始。

Controller 与 Broker 是角色，可以运行在不同进程，也可以由同一个进程承担。Controller 的多数派确认和业务分区的同步副本确认，是两套不同机制。

## 分区 Leader 切换

```text
承载 P0 Leader 的 Broker 失效
→ Active Controller 协调新 Leader
→ 元数据更新
→ 客户端刷新位置，转向新 Leader
```

Active Controller 协调新 Leader，依据的是副本资格和集群状态。基础 ISR 模型中，干净选举从存活且符合条件的同步副本中选择，因为这些副本具备延续安全日志前缀的条件。

如果没有安全候选，分区可能暂时不可用。允许非干净选举，可以让落后副本接任，较快恢复服务，但它缺少的记录可能包含已经确认的数据，因此会带来丢失风险。

启用 ELR 的版本会维护额外的安全候选。它们可能不在当前 ISR 中，却仍符合安全接任条件，不能把所有 ISR 外候选都直接判成非干净选举。

## 类比与区别

Redis 哨兵可以帮助理解“检测故障，再安排接任”，但 Kafka Controller 的职责还包括 Topic、分区、配置和副本位置等元数据管理。

Kafka 中的“Leader”也要看上下文：Active Controller 是元数据管理的领导者，分区 Leader 是某条业务日志的写入入口。一个集群可以有很多分区 Leader，同时只有一个当前 Active Controller；每个业务分区并不因此直接运行 Controller 那套 Raft。
