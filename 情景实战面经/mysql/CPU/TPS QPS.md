QPS ： queries per second 每秒执行的SQL语句 
TPS : Transactions per second 每秒完成的事务数

在实战中 
如果 QPS约等于 TPS 说明都是短事务 一个事务基本上一个SQL
如果 QPS远大于TPS 说明一个事务有多条语句 TPS反应事务吞吐能力
