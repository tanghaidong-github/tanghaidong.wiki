1. Redis 5大数据结构
1. string 
1. List 双端队列
1. Set 去重集合
1. hash 哈希表
1. Zset 排序集合
1. Redis 也有事务，用watch，multi和exec实现，这两个命令包起来的命令会批量执行redis，期间不允许其他客户端执行任务。相当于批量操作 和乐观锁。
1. redis的持久化 RDB和AOF
1. AOF append only file。就是执行日志。 可以控制多少个命令写一个日志
1. RDB 就是内存快照 可以控制多少次操作 save一次。
1. Redis 三种部署方式，单机，哨兵主从，集群方式。