## group by

WHERE 在分组前过滤行，HAVING 在分组后过滤组。

**能等价放进 WHERE 的行过滤条件，尽量提前过滤。** 聚合结果条件，例如 `COUNT(*) > 10`，仍应放在 HAVING，不能为了性能直接搬走。

调优：

- 无法利用索引完成分组时，MySQL 可能使用内存或磁盘临时表；不一定伴随全局排序，MySQL 8.0 的 GROUP BY 也不保证结果有序。
- 合适的索引可以利用 B+ 树的顺序减少分组开销，但要同时考虑 WHERE 条件和分组字段顺序。
- 需要结果有序时显式写 ORDER BY，再用执行计划确认临时表和排序成本。

## limit

```sql
SELECT * FROM t ORDER BY id LIMIT 100000, 10;
```

数据库通常要取出前 **100010** 条符合条件的记录，再丢掉前 100000 条，不能直接跳到第 100000 个结果。若还需要 filesort，处理量可能更大。

解决思路：先在较小的覆盖索引上完成分页，只查出这 10 条的主键，再拿主键回表。这叫延迟关联或子查询优化，**减少的是被丢弃行的回表成本，不能消除 OFFSET 扫描**。

```sql
SELECT t.*
FROM t
JOIN (SELECT id FROM t ORDER BY id LIMIT 100000, 10) p ON t.id = p.id
ORDER BY t.id;
```

连续翻页且不需要任意跳页时，可改成 `WHERE id > 上一页最大ID ORDER BY id LIMIT 10`。若按其他字段排序，要带上唯一键作为稳定的排序边界。
