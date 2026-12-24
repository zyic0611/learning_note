## 先定位：它解决什么问题

HashMap 线程不安全；Hashtable、`Collections.synchronizedMap` 是给整张表加一把锁，读写全串行，并发度低。ConcurrentHashMap 的思路是**把锁拆小 + 读操作不加锁**，让多个线程尽量并行。

**它只保证单个操作线程安全，多个操作组合起来不是原子的。** `get` 后计算再 `put` 仍可能丢更新，要按场景用 `putIfAbsent`、`compute`、`merge` 这些原子复合方法。

## 两代结构：JDK 7 分段锁 → JDK 8 桶锁 + CAS

| | JDK 7 | JDK 8 |
|---|---|---|
| 结构 | Segment 数组，每个 Segment 里是一个 HashEntry 数组（一个小 HashMap） | 一个 Node 数组，桶里是链表或红黑树 |
| 锁 | Segment 继承 ReentrantLock，锁住一整段 | 空桶用 CAS 放节点；有冲突时 `synchronized` 锁**桶的头节点** |
| 锁粒度 | 段（默认 16 段，最多 16 个线程写不同段） | 单个桶，冲突越分散并发越高 |
| 树 | 无 | 链表过长转红黑树 |

JDK 8 的 `table` 是延迟初始化的：第一次 put 才建数组（默认长度 16），负载因子 0.75，这些和 HashMap 一样。把锁从“段”细化到“桶”，是 JDK 8 并发度更高的关键。

## put 的流程（JDK 8，面试最常问）

1. **算 hash**：`(h ^ (h >>> 16)) & 0x7fffffff`。高位混进低位减少冲突，同时保证结果非负——负数留给特殊节点做标记。
2. **表还没初始化**：先 `initTable()`，用 `sizeCtl` 上的 CAS 抢初始化权，没抢到的线程让出 CPU 等待。
3. **桶是空的**：直接 CAS 把新 Node 放进桶，成功就结束，**这一步不加锁**。
4. **桶里是 ForwardingNode（hash = -1）**：说明正在扩容，当前线程调用 `helpTransfer` 帮忙迁移，再重试。
5. **桶里有节点**：`synchronized (桶的头节点)`，**加锁后再确认一次头节点没被换掉**，然后：
   - 链表：顺着找，key 相同就更新 value，找不到就尾插新节点；
   - 树桶（TreeBin）：走红黑树插入。
6. **收尾**：链表长度到 8 时尝试树化；最后 `addCount` 增加计数，顺便判断要不要扩容。

## get 为什么可以不加锁

`get` 全程不加锁，靠的是“读到的节点都已经发布好”：

- `Node.val` 和 `Node.next` 都是 `volatile`，表元素的读也按 volatile 语义，能读到其他线程已经写进去的值；
- 遇到 `ForwardingNode`（正在扩容）：它的 `find` 会转到新表继续查，**不参与搬迁、也不阻塞**；
- 遇到 `TreeBin`（树桶）：正常走红黑树查找；如果正好有线程在改这棵树，就退化成遍历它维护的链表，也不阻塞。

所以 get 不会被 put 或扩容卡住。代价是：**get 看到的是某个已发布的瞬间的值，不是全表同一时刻的快照**，并发修改时不同 key 可能来自不同时刻。

## 为什么不允许 null 键和 null 值

`get(key)` 返回 null 只有一种解释：没有这个映射。如果允许 value 为 null，就分不清“key 不存在”和“key 存在但值是 null”；并发下 `containsKey` 再 `get` 的两步之间状态也会变，补不回来。key 为 null 同理，没法计算 hash 定位。

## 多线程协助扩容

- 元素个数达到阈值（容量 × 0.75）时扩容，新表是旧表的两倍。
- 扩容不是某个线程包干：线程通过 `transferIndex` 领取一段桶区间（步长至少 16），**别的线程 put 时遇到 ForwardingNode，也会调用 helpTransfer 来帮忙**。
- 迁移一个桶时，按 `hash & oldCap` 拆成低位、高位两条链，分别放到新表的 `i` 和 `i + oldCap`，和 HashMap 扩容一个思路。
- 旧桶搬完后放一个 `ForwardingNode`（hash = -1，指向新表）做标记：
  - get 遇到它 → 去新表查；
  - put 遇到它 → 先帮忙扩容，再继续。
- 所有桶搬完，新表替换旧表。

## size 为什么只是“估计”

JDK 7：先无锁累加各 Segment 的 count，最多试两次，发现统计期间有变化，就把所有 Segment 锁住再算一遍。

JDK 8：用 `baseCount` + `CounterCell[]` 分散计数竞争（和 LongAdder 一个思路），`sumCount()` 把它们加起来。汇总时其他线程还在改，所以**并发下 size 不保证精确**，没有并发修改时才准确。

迭代器也一样是**弱一致**的：遍历时允许并发修改，不抛 `ConcurrentModificationException`，但也不保证看到某个瞬间的完整快照。所以“size 小于限额就 put”不是严格的限额控制。

## 树化：8、6、64 怎么理解

- 链表长度达到 8（源码常量 `TREEIFY_THRESHOLD`）时尝试树化；
- 但表长度小于 64 时**先扩容、不树化**，小表靠扩容分散冲突更划算；
- 扩容拆分后，树桶里的节点数不超过 6 时退回链表。

树桶在桶数组里放的是 `TreeBin`，不是 `TreeNode`：红黑树旋转会让根节点变化，桶里需要一个稳定的外壳，`TreeBin` 持有根节点 root，还维护一条按插入顺序串起来的链表。特殊节点的 hash 都是负数：ForwardingNode 是 -1，TreeBin 是 -2，所以普通节点的 hash 要保证非负。

## 复合操作：两步别当一步

| 方法 | 作用 |
|---|---|
| `putIfAbsent(k, v)` | key 不存在才放入 |
| `computeIfAbsent(k, fn)` | 不存在时用函数算一个放进去，整个过程锁住这个桶 |
| `compute(k, fn)`、`merge(k, v, fn)` | 原子地按旧值算出新值并写回 |
| `replace(k, old, new)`、`remove(k, old)` | 值匹配才替换/删除 |

注意：`computeIfAbsent` 的回调里**不要再更新同一个 map 的其他 key**，否则可能死锁或抛 `IllegalStateException`；回调要短，因为它持着桶锁。

## 面试常追问

- **JDK 8 为什么用 synchronized 而不是 ReentrantLock？** 锁粒度已经细到桶头节点，不需要超时、可中断、公平、多 Condition 这些功能；synchronized 在 JDK 6 后有优化，无竞争开销小，而且异常自动释放，不用给每个桶额外建锁对象。
- **为什么锁头节点？** 头节点就是桶的“门牌”，同一个桶的写操作锁同一个对象；加锁后再确认头节点没变，防止扩容或替换后锁错对象。
- **扩容时 get 会阻塞吗？** 不会，遇到 ForwardingNode 去新表查。
- **ConcurrentHashMap 为什么比 Hashtable 快？** Hashtable 一把锁锁整表，读写串行；CHM 读不加锁，写只锁一个桶。
- **能完全替代 HashMap 吗？** 单线程或不需要并发时 HashMap 更省内存也更快；CHM 不允许 null，也不提供快照语义。

## 面试怎么答

问“说说 ConcurrentHashMap 的原理”，按这条线答：

1. **定位**：线程安全的哈希表，单个操作原子，多个操作组合不原子。
2. **结构**：JDK 7 是 Segment 分段锁（默认 16 段，ReentrantLock）；JDK 8 改成 Node 数组 + 链表/红黑树，锁粒度细化到桶。
3. **put**：空桶 CAS 放节点；桶非空时 synchronized 锁头节点再插入或更新；遇到 ForwardingNode 帮忙扩容；最后 addCount 判断扩容。
4. **get**：不加锁，靠 volatile 读、ForwardingNode 转新表、TreeBin 读。
5. **扩容**：多线程按区间协助迁移，按 `hash & oldCap` 拆高低位，旧桶放 ForwardingNode。
6. **边界**：size 是估计值，迭代器弱一致，复合操作用 putIfAbsent / compute 等。

**一句话记住：** JDK 7 分段锁，JDK 8 锁桶头；空桶 CAS，冲突 synchronized，读靠 volatile 不加锁，扩容多线程一起搬，size 只是估计。
