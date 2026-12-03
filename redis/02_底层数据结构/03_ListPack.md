## ListPack

Redis 5.0 引入，最初用于 Stream；7.0 起在 Hash、ZSet 和 quicklist 节点中替代 ziplist。核心改进是**不再记录前一个节点的长度，避免连锁更新**。

### entry结构修改

- encoding 当前节点的编码类型
- data 真实数据
- backlen：当前 entry 的 encoding 与 data 合计长度，不包含 backlen 自身

把自身编码和数据的长度放在尾部。前面的节点变大，不会迫使后续节点修改长度字段。仍然是连续内存，所以插入、删除仍可能需要搬移数据，并不是都变成 O(1)。

### 反向遍历

- 从当前 entry 起点向前一个字节，就来到前一 entry 的 backlen 末尾；反向解码得到其 encoding+data 长度，再结合 backlen 自身占用的字节数，退到前一 entry 的起点。

### 顺序遍历

读取 entry 的 encoding，就能确定数据表示和长度。跳过 encoding、data 以及对应的 backlen，即可到达下一个 entry。这里没有 ziplist 的 prevlen 字段。
