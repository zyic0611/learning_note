CPU 不高、磁盘 IO 打满、RT 上涨，没有慢 SQL、没有大量回表（排除 CPU 型开销）

IO瓶颈的本质就是Mysql要向磁盘写数据 或者读数据 await飙升 CPU空闲。 理解为io密集型业务

所以分为两类 写IO和读IO

写IO：
1、Buffer Pool里 脏页过多 --本来脏页刷盘可以由后台线程异步慢慢执行落盘 虽然还是随机IO，但是由于脏页过多 前台线程不得不执行同步刷盘 随机IO立刻阻塞后续请求 不再由后台异步慢慢消化 
2、RedoLog日志满了 这个满是在磁盘上满 因为是环形的 当写指针快追上checkpoint了 此时就无法继续写入redolog 要求bufferpool里的脏页立刻刷盘 让checkpoint推进 否则就会阻塞新的redolog的写入 此时就会开始bufferpool的脏页刷盘 后台线程开始疯狂刷盘 用户线程可能也会被迫同步刷盘 则产生大量的随机IO IO被打满
3、BinLog/RedoLog写入 如果配置了 刷盘策略为1  双1 策略也就是同步刷入 则每次事务commit的时候 log都强制刷盘 高并发下产生大量的同步磁盘IO

读IO
1、Buffer Pool 太小，要读的页面放不进内存
2、读冷数据 在磁盘内
