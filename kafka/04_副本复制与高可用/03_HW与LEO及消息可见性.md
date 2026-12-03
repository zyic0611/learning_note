# HW 与 LEO 及消息可见性

**LEO 看副本追加到哪里；HW 看已复制提交到哪里；消费组 Offset 看业务从哪里恢复。**

## 三种位置

| 位置 | 所属 | 含义 |
| --- | --- | --- |
| LEO | 每个副本 | 下一条追加记录的逻辑 Offset |
| HW | 日志复制状态；此处看 Leader | 普通消费者只能读 Offset < HW |
| committed Offset | Group + Topic + Partition | 恢复消费的下一读取位置 |

LEO 不是字节位置；Leader 和 Follower 都有自己的 LEO。

## 一个例子

```text
Offset：   0  1  2
Leader：  [A][B][C] → LEO=3
F1：      [A][B][C] → LEO=3
F2：      [A][B]    → LEO=2

三者都在 ISR，Leader 当前 HW=2
→ A、B 可读；C 尚不可读
```

基础模型可理解为：HW 根据 Leader 已知的 ISR 成员复制进度最小值推进。

**不是所有副本实际 LEO 的实时最小值。** Leader 获知进度有延迟；水位推进受同步集合、成员变化等规则约束。ISR 外落后副本不直接按普通 ISR 模型拖住水位。

## 与 acks 的关系

```text
acks=1：  Leader 追加 C → 可回复成功 → 后续复制、HW 越过 C
acks=all：Leader 追加 C → 复制提交、最低门槛满足 → 可回复成功
```

`acks=1` 只降低生产确认要求，不降低消费者 HW 可读边界。

