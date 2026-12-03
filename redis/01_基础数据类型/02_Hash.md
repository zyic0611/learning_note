Hash可以理解为 java中 存在内存里的 `Map<String,Map<String,String>>`

所以本质上也是 k-v结构 key是String  Value是一个 k-v都是 String的哈希表。

## 底层存储

**Hash 是对外的数据类型，紧凑结构和哈希表是两类底层实现。**

数据量小的时候 ：

字段少、字段名和值都短时，使用紧凑的连续内存结构。Redis 7.0 起以 listpack 替代此前的 ziplist；是否转为 hashtable 取决于元素数量、长度等配置阈值。

优点：

节约内存

缺点：

查找需要顺序遍历，复杂度 O(N)。数据量小时，连续内存对 CPU 缓存友好，可以用很小的遍历代价节省指针空间。

数据量大的时候

转换成真正的hashtable

## 命令与避坑

`HSET key field value`、`HGET key field` 设置和获取单个字段

`HMSET 、HMGET` 批量操作  （新版本中HSET已经支持多个field-value传入 HMSET已经被视为废弃）

`HINCRBY key field increment` 对Hash中某个具体的字段进行原子加减

`HGETALL key`：

问题： 获取HASH中所有字段和值 如果hash里存了很多属性 会长时间占用主线程，并产生大量网络传输

可以用 `HSCAN` 游标迭代，减少单次全量读取的压力。`COUNT` 是提示值，不保证每批条数；迭代不是一致性快照，可能返回重复项。

## 业务1:对象存储

经常需要缓存 实体对象

### 用String 存Json

缺点

如果对象每10s就需要更新某一个字段

用普通 String 保存 JSON，局部修改通常要先 GET 整体内容，反序列化后修改，再序列化并 SET 回去。

非常消耗CPU和网络IO 在高并发情况下会引发严重的并发覆盖问题 容易被旧的json覆盖

### Hash存储

实现局部更新很简单 只需要一句

`HSET key field  newvalue`

##  业务2 归类存放

如果有一百万个 状态数据

如果都用String存储 redis就会在最外层的全局字典中产生100万个key

 每个独立 key 都有字典项、对象头等额外开销，设置 TTL 还需要过期元数据。

按业务分组存进 Hash，可以减少顶层 key 的开销，小 Hash 还可能使用 listpack。**不要把一百万条数据塞进一个 Hash**：它会超过紧凑编码阈值，形成大 key。节省多少内存应以实际测量为准。

## hash局限性

String JSON 和 Hash 的选择，除了局部更新，也要看过期粒度。

TTL 能力要看版本：**Redis 7.4 之前，原生过期时间主要作用在整个 key 上；7.4 起支持 `HEXPIRE` 等字段过期命令。**

Hash的问题：

在不支持字段过期的旧版本中，Hash 存 50 个属性时，不能直接让其中一个 field 在 1 小时后过期，只能设置整个 Hash 的 TTL。

导致如果想让hash里的某个数据过期 要么通过代码在应用层处理 要么把数据拆分成独立的key。

使用string：

每一个属性都是单独的string key 可以为每一个key设置不同的过期时间。

## 渐进式rehash

Hash 转为 hashtable 后，就要面对扩容问题。**如果一次性迁移所有数据，会长时间阻塞主线程，所以 Redis 采用渐进式 rehash。**

所以内部维护两个hash表 h0 h1
扩容的时候 不是一次性搬运。相关读写操作会顺便搬运一部分数据到新表；数据库字典还可由定时任务推进迁移。 并且扩容之后的添加操作 都是添加到新hash表。
