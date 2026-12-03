# Leader 与 Follower 复制链路

**Leader/Follower 是分区副本的角色，不是整个 Broker 的主从身份。**

## 物理分布

```text
Broker 1：P0 Leader   ｜P1 Follower
Broker 2：P0 Follower ｜P1 Leader
```

每个分区有一个 Leader，其余副本为 Follower；副本数为 1 时没有 Follower。同一分区的副本不会正常分配到同一 Broker。

## 复制链路

```text
Producer → P0 Leader 所在 Broker → 追加记录 C
                  ↑
Follower 所在 Broker 主动拉取
                  ↓
            C 追加到本地副本
```

Follower 主动拉取，不是 Leader 逐条推送。复制保持记录 Offset 对应，短暂落后正常。

## 进度与接任

- Leader 本地追加完成，不代表其他副本已经完成复制。
- Leader 根据 Follower 的拉取进度跟踪复制情况。
- Leader 故障后，由 Controller 协调符合条件的副本接任。
- 客户端更新元数据后改向新 Leader 请求。

增加副本提供容灾，不把同一逻辑分区变成多个独立消费单位。
