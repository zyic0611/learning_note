# Leader 与 Follower 复制链路

只把消息放在一台 Broker 上，这台机器故障就会影响整条分区日志。Kafka 因此为同一个分区保存多个副本，让其他节点也持有这份日志。

多个副本需要一个明确的写入入口，避免各自接受写入后形成不同顺序。**Leader 负责这个分区的正常写入，Follower 复制 Leader 的日志。**

## 物理分布

Leader/Follower 是分区副本的角色，不是整个 Broker 的主从身份：

```text
Broker 1：P0 Leader   ｜P1 Follower
Broker 2：P0 Follower ｜P1 Leader
```

每个分区有一个 Leader，其余副本为 Follower；副本数为 1 时没有 Follower。同一分区的副本不会正常分配到同一 Broker。

因此 Broker 1 可以负责 P0 的写入，同时备份 P1；Broker 2 也可以承担相反的角色。分区把工作拆开，副本把同一份工作复制到不同机器。

## 复制链路

以生产者写入消息 C 为例：

```text
生产者 → P0 Leader → 在分区日志中追加 C
Follower 发起拉取 → Leader 返回所需记录 → Follower 在本地追加 C
```

Follower 持续带着自己的读取位置向 Leader 拉取，只取尚未复制的部分。复制时保留记录对应的 Offset，让各副本保存同一条逻辑日志。

Follower 追加 C 后，在后续拉取中报告更新后的进度，Leader 才能得知它已经追到哪里。因此“Follower 实际写完”和“Leader 已知道它写完”也可能隔着一点时间。

**复制是异步追赶，Leader 本地追加完成不代表其他副本也完成了。** 生产者是否等待复制，要看写入确认方式，见 [[03_acks与发送成功的含义]]。

## 进度与接任

Leader 根据拉取进度跟踪 Follower 的追赶情况，系统维护哪些副本仍符合同步要求。短暂落后很正常，但持续跟不上会影响同步集合，见 [[02_ISR与min.insync.replicas]]。

Leader 故障后，由集群 Controller 协调符合条件的副本接任。客户端刷新分区信息，再改向新 Leader 请求。新 Leader 能继续工作，依赖的是它已经保存的日志，不能凭空补出未复制过来的记录。

增加副本可以降低单节点故障风险，也会增加复制流量和存储量。它仍然是同一个逻辑分区；普通消费组不会因此多出几个独立的分区处理单位。
