# HashMap

JDK 8 的 HashMap 是**数组 + 链表 + 红黑树**，线程不安全，允许一个 null key 和多个 null value。下面以 OpenJDK 8 为例。

## 一次 put 的流程（面试主线）

1. **算 hash**：`(h = key.hashCode()) ^ (h >>> 16)`，把高 16 位混进低 16 位，让低位分布更均匀；key 为 null 时 hash 直接是 0。
2. **定位桶**：`(n - 1) & hash`，n 是数组长度。表还没初始化就先 `resize()` 建一个默认长度 16 的数组。
3. **桶是空的**：直接放一个新 Node。
4. **桶里有节点**：先比 hash，再比 `==` 或 `equals()`：
   - 是同一个 key：覆盖 value，返回旧值；
   - 不是：是树节点就走红黑树插入；是链表就顺着找，找不到就**尾插**到链表末尾。
5. **可能树化**：链表长度到 8 时尝试 `treeifyBin`；表长不足 64 就先扩容。
6. **可能扩容**：`++size > threshold`（容量 × 0.75）时扩容，容量翻倍。

get 就是把第 1、2 步再走一遍，找到桶后比较 hash 和 equals，在链表或树里查。哈希分布均匀时，put/get 平均是 O(1)；最坏链表是 O(n)，树化后是 O(log n)。

## 为什么容量是 2 的幂

- 定位用的是 `(n - 1) & hash`。只有 n 是 2 的幂，`n - 1` 的低位才全是 1，按位与等价于 `hash % n`，而且比取模快。
- 扩容时容量翻倍，新下标只比旧下标多一位：`(hash & oldCap) == 0` 留在原位置，否则移到 `原位置 + oldCap`，不用重新算每个 key 的 hash。

构造 `new HashMap<>(initialCapacity)` 时，传入的容量会被 `tableSizeFor` 向上取整到 2 的幂。

## 扩容：拆成低位链和高位链

容量从 16 变 32，每个节点只需看 hash 的“新增那一位”（`hash & 16`）：

- 为 0：留在原下标 i；
- 不为 0：移到 i + oldCap。

JDK 8 把每个桶拆成低位、高位两条链，**保持原来的相对顺序**，不用对每个 key 重新调 `hashCode()`。

## 树化：8、6、64 别背死

- 链表节点数到 8（`TREEIFY_THRESHOLD`）时尝试树化；按 put 路径计数，常见是插入第 9 个节点时触发，不是“第 8 个一定变树”。
- 表长度小于 64（`MIN_TREEIFY_CAPACITY`）时**先扩容、不树化**：小表靠扩容分散冲突更划算。
- 扩容拆分后，树桶节点数 ≤ 6（`UNTREEIFY_THRESHOLD`）时退回链表。
- 6 和 8 之间留了缓冲，避免在阈值附近来回转换。

为什么要红黑树：冲突严重时链表查询是 O(n)，红黑树是 O(log n)，防止哈希碰撞把查询性能打穿。

## JDK 7 和 JDK 8 的区别

| | JDK 7 | JDK 8 |
|---|---|---|
| 结构 | 数组 + 链表 | 数组 + 链表 + 红黑树 |
| hash 扰动 | 多次移位异或，较复杂 | 一次 `h ^ (h >>> 16)` |
| 插入 | 链表**头插** | 链表**尾插** |
| 扩容迁移 | 逐个重新计算位置，头插会反转顺序 | 拆成高低位两条链，保持顺序 |

## 为什么线程不安全

- **JDK 7 扩容成环**：头插法迁移时，两个线程同时扩容，可能把节点互相指成环；之后 get 走到这个桶就会死循环，CPU 打满。
- **JDK 8 数据覆盖**：两个线程同时判断某个桶为空、同时 put，后写的会覆盖先写的；size 也可能不准，元素丢失。
- JDK 8 改尾插避免了成环，但**没有解决并发安全问题**。

并发场景用 [ConcurrentHashMap](ConcurrentHashMap.md)；简单包装可以用 `Collections.synchronizedMap`（整表一把锁，读写串行）。

## null 和可变 key

- 允许一个 null key（hash 为 0，放在 0 号桶）和多个 null value。`get(key)` 返回 null 时分不清“没有这个 key”还是“value 是 null”，要判断存在性用 `containsKey`。
- key 入表后不要修改参与 `hashCode()`、`equals()` 的字段，否则 hash 变了，逻辑上存在的条目会找不到。
- 自定义 key 要遵守契约：`equals` 相等的对象，`hashCode` 必须相等。

## 面试常追问

- **负载因子为什么是 0.75？** 时间和空间的折中：太高冲突多、查询慢；太低浪费空间、频繁扩容。默认 0.75 下容量 16 的阈值是 12。
- **为什么树化阈值是 8？** 哈希均匀时桶内节点数近似泊松分布，长度到 8 的概率极低，正常不会树化；树节点更占内存，只在冲突严重时才转。
- **为什么 JDK 8 引入红黑树？** 链表最坏 O(n)，树化后 O(log n)。
- **遍历顺序固定吗？** 不固定，扩容后可能变。要顺序用 LinkedHashMap（插入序/访问序），要排序用 TreeMap。
- **遍历时怎么删除？** 用 `Iterator.remove()` 或 `removeIf()`，不要在 for-each 里直接 `map.remove()`，否则抛 `ConcurrentModificationException`。
- **HashSet 和 HashMap 什么关系？** HashSet 底层就是一个 HashMap，元素当 key，value 是共享的静态对象。

## 面试怎么答

问“说说 HashMap 的原理”，按这条线答：

1. **结构**：JDK 8 是数组 + 链表 + 红黑树，默认容量 16、负载因子 0.75，允许一个 null key。
2. **put**：hash 扰动 → `(n - 1) & hash` 定位 → 空桶直接放 → 冲突比 hash 和 equals，相同覆盖、不同尾插 → 链长到 8 尝试树化（表长 < 64 先扩容）→ size 超阈值翻倍扩容。
3. **扩容**：容量翻倍，按 `hash & oldCap` 拆高低位链，不用重算 hash。
4. **线程安全**：不安全，JDK 7 并发扩容可能成环，JDK 8 可能覆盖丢数据；并发用 ConcurrentHashMap。

**一句话记住：** 数组定位、链表解决冲突、红黑树兜底、0.75 触发翻倍扩容、按一位拆高低位；不是线程安全的。

实现参考：[OpenJDK 8 HashMap](https://github.com/openjdk/jdk8u/blob/master/jdk/src/share/classes/java/util/HashMap.java)。
