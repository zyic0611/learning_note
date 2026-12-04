书写顺序：

`SELECT ... FROM ... JOIN ... ON ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT ...`

理解语义时，可以按下面的逻辑顺序推演。**这不是物理执行顺序**：优化器会做条件下推、连接重排等优化，也不一定真的生成中间大表。

1. FROM / JOIN / ON：确定数据来源和连接条件，形成逻辑上的基础结果。
2. WHERE：分组前过滤行。此时还没分组，不能直接用 SUM、COUNT 等组聚合结果作为条件。
3. GROUP BY：按字段值分组。
4. HAVING：过滤分组结果，可以用聚合函数，例如每组 `COUNT(*) > 100`。
5. SELECT：选择输出列和表达式。WHERE 不能使用同层 SELECT 定义的别名；MySQL 对 GROUP BY、HAVING、ORDER BY 的别名使用有扩展支持。
6. ORDER BY：对结果排序。
7. LIMIT：截取需要返回的行。
