# 子查询

子查询不一定慢，JOIN 也不一定更快。要看能否被优化器改写、能否走索引，以及实际扫描量。

比如相关子查询：

```sql
SELECT * FROM users u
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = u.id
);
```

逻辑上是对每个 user 判断有没有订单；**EXISTS 找到一个匹配就可以停止**。

实际执行不一定逐行重复完整子查询：MySQL 8.0.16 起，符合条件的 EXISTS 可以像 IN 一样转换为半连接。

也可以写成：

```sql
SELECT DISTINCT u.* FROM users u
INNER JOIN orders o ON u.id = o.user_id;
```

这里需要 DISTINCT，是因为一个用户可能有多个订单，普通 JOIN 会产生多行。去重也有成本，所以改成 JOIN 未必更快。比较时重点看 `orders.user_id` 索引、半连接策略和执行计划。

## IN&EXISTS

可以这样理解语义：

- IN：判断外层值是否属于子查询结果集合。
- EXISTS：判断子查询是否至少返回一行。

“内表小用 IN，外表小用 EXISTS”只能作为早期执行模型的直觉。优化器可能采用半连接、物化或相关执行，实际顺序不由关键字固定决定。

另外，NOT IN 遇到 NULL 时可能产生 UNKNOWN，与 NOT EXISTS 的语义不同，改写前必须检查空值。
