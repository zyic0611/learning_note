# List 接口

List 是**有序、可重复、能按下标访问**的集合。“有序”指元素有确定的位置顺序，不是自动排序。常用实现：ArrayList、LinkedList、Vector、CopyOnWriteArrayList。

## ArrayList：数组带来的取舍

- 底层是 `Object[] elementData`，按下标访问是 O(1)。
- 尾部追加平均摊还 O(1)；触发扩容的那次要复制整个数组，O(n)。
- 中间插入、删除要移动后面的元素，O(n)。

**扩容机制（JDK 8）**：无参构造先指向共享空数组，第一次 add 才分配容量 10；容量不够时新容量约为旧容量的 1.5 倍（`oldCapacity + (oldCapacity >> 1)`），用 `Arrays.copyOf` 复制。能预估数据量时给初始容量，减少复制。

连续的是元素引用，不保证被引用的对象连续；数组比逐节点追指针更利于缓存局部性，所以日常列表优先 ArrayList。

## LinkedList：链表带来的取舍

- 底层是双向链表，节点保存前后指针，同时实现了 List 和 Deque。
- 头尾增删 O(1)；`get(index)` 从两端中较近的一端遍历，最坏仍是 O(n)；`remove(index)` 也要先找位置，总体 O(n)。
- 每个节点有额外指针开销，内存不连续、缓存不友好。

所以“经常插入删除就用 LinkedList”不完整：**先看是不是头尾操作、是否需要按下标访问**。中间插入 ArrayList 要搬元素，LinkedList 要先遍历找位置，都不快。

| | ArrayList | LinkedList |
|---|---|---|
| 底层 | 动态数组 | 双向链表 |
| 随机访问 | O(1) | O(n) |
| 尾部追加 | 摊还 O(1)，偶尔扩容复制 | O(1) |
| 中间插入/删除 | O(n) 移动元素 | 找位置 O(n) + 改指针 O(1) |
| 内存 | 连续数组，可能预留空间 | 每个节点多两个指针 |
| 适合 | 查多、尾部追加 | 头尾频繁增删、当队列/栈用 |

## 遍历时删除：fail-fast

ArrayList 的迭代器记录 `expectedModCount`，集合结构变化会让 `modCount` 改变。用 for-each 遍历时直接 `list.remove()`，下一次迭代检查发现不一致就抛 `ConcurrentModificationException`。

- 正确做法：`Iterator.remove()`（会同步更新 expectedModCount）、`removeIf()`，或倒序按下标删。
- **fail-fast 是尽早暴露错误用法，不是并发安全保证**，不保证每次都能检测到。
- 单线程也会触发，不是“多线程才有”。

`List<Integer>` 还有重载陷阱：`remove(1)` 删下标 1，`remove(Integer.valueOf(1))` 删第一个值为 1 的元素。

## ArrayList 为什么线程不安全

add 要经过“检查容量 → 可能扩容 → 写入数组 → size++”，多步操作没有同步：

- 两个线程同时写同一个位置，后写的覆盖先写的；
- size++ 不是原子操作，计数可能丢；
- 扩容时不同线程可能操作不同的数组副本，元素丢失。

解决办法：

| 方案 | 做法 | 适用 |
|---|---|---|
| `Collections.synchronizedList` | 包装类，给每个方法加同一把锁 | 通用；遍历、复合操作还要自己加锁 |
| `CopyOnWriteArrayList` | 写时复制、读不加锁 | 读多写少，见 [CopyOnWriteArrayList](CopyOnWriteArrayList.md) |
| `Vector` | 方法级 synchronized，老集合 | 不推荐新代码使用 |
| 业务层统一加锁 | 所有访问走同一把锁 | 需要多个操作原子执行时 |

注意：线程安全列表只保证单次方法原子，`contains` 再 `add` 这类复合操作仍不是原子的。

## 面试常追问

- **ArrayList 和数组的区别？** 数组长度固定；ArrayList 自动扩容，封装了增删查和迭代，只能存对象（基本类型靠装箱）。
- **ArrayList 扩容为什么是 1.5 倍？** 折中：一次扩太多浪费空间，太少又频繁复制；1.5 倍也能用一次右移算出来。
- **为什么 ArrayList 查询快？** 数组连续内存 + 下标直接寻址，O(1)。
- **LinkedList 能当队列吗？** 可以，实现了 Deque，头尾操作 O(1)；但纯队列场景 ArrayDeque 通常更合适（数组实现、没有节点开销）。
- **fail-fast 和 fail-safe 区别？** fail-fast 发现结构变化就抛 CME（ArrayList、HashMap）；fail-safe 遍历快照或副本，不抛异常（CopyOnWriteArrayList、ConcurrentHashMap）。
- **怎么安全地遍历删除？** `Iterator.remove()` 或 `removeIf()`；不要 for-each 里直接 `list.remove()`。

## 面试怎么答

问“ArrayList 和 LinkedList 的区别”，按这条线答：

1. **底层**：ArrayList 是动态数组，LinkedList 是双向链表。
2. **访问**：ArrayList 按下标 O(1)；LinkedList 要遍历，O(n)。
3. **增删**：ArrayList 中间增删要移动元素 O(n)，尾部追加摊还 O(1)；LinkedList 头尾 O(1)，中间要先找位置 O(n)。
4. **内存**：ArrayList 连续内存缓存友好；LinkedList 节点有指针开销、缓存不友好。
5. **场景**：读多写少、尾部追加用 ArrayList；头尾频繁增删、当队列用 LinkedList（或 ArrayDeque）。

**一句话记住：** ArrayList 是会自动扩容的数组，查快、中间改慢；LinkedList 是双向链表，头尾快、随机访问慢；两者都不是线程安全的，fail-fast 只是查错不是并发保护。
