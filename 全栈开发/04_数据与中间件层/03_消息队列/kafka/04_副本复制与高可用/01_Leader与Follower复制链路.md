# 副本怎样复制

**Leader/Follower 是某个分区的角色，不是整个 Broker 的主从身份。** 一个 Broker 可以同时领导 P0、跟随 P1，同一分区的副本正常分散在不同 Broker。

```text
Producer → Leader 追加
Follower → 主动 Fetch → 追加到本地副本
         → 后续 Fetch 携带新的读取位置
Leader 得知复制进度，推进相应水位
```

Follower 主动拉取，不是 Leader 逐条推送；复制记录保持同一分区的 Offset 对应。暂时落后是正常现象，但 Leader 写完不代表所有副本已复制。

复制主要提高容灾能力，副本数不变成普通消费组的独立处理并行度。客户端通常按元数据向 Leader 请求；特殊的副本读取配置是另外的路径。

Leader 故障后，Controller 协调符合规则的副本接任，客户端刷新元数据后改向新 Leader。旧分叉尾部需要按新主线校验和修正，不能把多个副本尾部简单拼接。
