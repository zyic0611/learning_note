# 复制、可读与恢复的几种位点

| 位点 | 含义 |
|---|---|
| LEO | 某个副本下一追加位置，Leader、Follower 各自有一个 |
| HW | 复制提交边界，普通读取不返回 Offset ≥ HW 的尾部 |
| LSO | 事务稳定边界，按排他边界表达，read_committed 只读取其前方 |
| committed Offset | 消费组保存的下一恢复位置，不是副本水位 |

## 用三副本看 HW

```text
Leader：[A][B][C]，LEO=3
F1：    [A][B][C]，LEO=3
F2：    [A][B]，   LEO=2
三者都在ISR，HW=2 → A、B可读，C还不可读
```

基础理解是同步副本已有的共同前缀。实际由 Leader 已知进度推进，通知有延迟，ISR 变更与加入过程也影响更新，不能直接取所有副本瞬时 LEO 的最小值。

**acks=1 允许先确认本地追加，不降低 HW 读取边界。** 当前版本的最低 ISR 对水位的约束见 [ISR](02_ISR与min.insync.replicas.md)。

## 事务为什么还需要 LSO

按这里的排他边界，LSO 可理解为 HW 与最早尚未稳定结束的事务起点中的较小者。比如 HW=10、最早未结束事务从5开始，read_committed 暂时读不到5及以后的部分，包括后面的非事务记录。

事务结束后稳定边界再推进，read_committed 还会过滤中止事务。read_uncommitted 可读 HW 前的事务记录，不等于能读未复制提交的尾部。
