快速列表

## 为什么出现

redis3.2之前 list的底层实现有两种 根据数据量切换

**纯双向链表** linkedlist

节点分散在内存各处 容易产生内存碎片

 附加空间很高 在常见 64 位环境中，每个节点仅 prev、next 两个指针就占 16 字节

**纯压缩列表**ziplist

一块连续的虚拟地址空间，数据量很大时扩容和搬移成本高，也更难找到合适的分配空间；不要求物理页连续。

中间元素的插入或者修改会引起 连锁更新的问题

## 底层

本质上是一个由ziplist/listpack作为节点的双向链表

架构：

`[ziplist/listpack] <-> [ziplist/listpack] <-> [ziplist/listpack]`

## 解决

### 避免整条 List 共用一块巨型连续内存

如果一个ziplist太大了 就不往里添加数据 而是新建一个ziplist 通过链表指针连接

降低了单块连续内存的申请和搬移压力

也把连锁更新的范围限制在一个ziplist里

### 降低了指针开销

用quicklist 指针数量只跟内部ziplist节点数量有关 比纯链表大大减少

### 两端操作依然迅速

最外层能直接定位头尾，内部节点大小又受到限制，所以单元素 `LPUSH`、`RPUSH` 通常为 O(1)；一条命令插入 N 个元素则为 O(N)。

## 升级

Redis 7.0 起，quicklist 的紧凑节点改为 listpack，消除了 ziplist 的连锁更新。Redis 7.2 起，小 List 还可以直接用 listpack，达到转换条件后再使用 quicklist。
