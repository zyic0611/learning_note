首先对于 Redis 来说，数据都是 key-value 结构。**String 是 value 的数据类型**，可以存文本、数字的字符串表示，也可以存图片、序列化对象等二进制数据。

底层编码有 `int`、`embstr`、`raw`。能表示为整数且满足编码条件时可以用 `int`；字符串编码使用 Redis 自己的 SDS。`embstr` 把对象头和短字符串放在一次分配中，`raw` 则分开分配。**String 是对外类型，SDS 是底层结构，不能直接画等号。**

## 高频指令

`SET key value`、`GET key`  基础的存取

`MSET k1 v1 k2 v2`、`MGET k1 k2`批量存取

细节：批量 `MGET` 可以减少网络往返（RTT，Round-Trip Time）。但一次取几万个 key，大量遍历和返回数据仍会拖慢主线程。可以从每批一两百个开始压测，结合 value 大小调整；Cluster 中多 key 还要满足同槽要求。

`SETEX key seconds value` 设置值的同时设置过期时间，也可以用 `SET key value EX seconds`。**设置值与 TTL 是一个原子操作**。分开执行 `SET` 和 `EXPIRE`，中间客户端宕机可能留下没有过期时间的 key。`SETNX` 的 NX 表示“不存在才设置”，与过期时间无关。

`SETNX key value` (set if not exist) key不存在才设置成功。 是早期实现分布式锁的基石命令。

## 原子计数

`INCR key` 、`DECR key` 将key中存储的数字值 +1 -1 要求值能解析为有符号 64 位整数，越界会报错

`INCRBY key increment` 、`DECRBY key decrement`  增减指定步长

### 高并发的重要性

Redis 在主线程串行执行普通命令，**单条 `INCR` 是原子的**。同一个 key 收到 10000 次成功执行的 `INCR`，期间没有其他修改且未溢出，结果就增加 10000，不会出现应用层“先读再加再写”的丢失更新。请求超时后重试可能重复计数，原子性不等于业务只执行一次。
