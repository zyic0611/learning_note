# Log 与 Segment 及 Offset 定位

**Partition 是逻辑日志；Segment 是磁盘分段；Offset 是逻辑编号，不是字节位置。**

## 分段存储

```text
P0 日志（示意）
├── Segment 1：Offset 0～999
├── Segment 2：Offset 1000～1999
└── Segment 3：Offset 2000～…… ← 当前活动段
```

实际主要按大小、时间等条件滚动，不固定每 1000 条切段。每个 Segment 通常包含 `.log` 数据、`.index` Offset 索引和 `.timeindex` 时间索引。

## 根据 Offset 查找

```text
读取 Offset 1500
→ 根据段的起始 Offset 找到 Segment
→ 稀疏索引找不大于目标的最近索引项
→ 得到文件字节位置
→ 从附近顺序扫描记录批次，找到目标或后续可用记录
```

稀疏索引不为每条消息建条目：缩小扫描范围，同时降低索引体积与维护开销。

时间索引辅助按时间定位附近范围，再通过 Offset 索引与扫描找到记录。

