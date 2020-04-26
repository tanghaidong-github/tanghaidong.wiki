
1. 四个隔离级别
1. 读未提交 脏读
1. 读提交 不可重复度，因为多次读取结果可能不一致
1. 可重复度 mysql默认级别，可能出现幻读现象
1. 串行读 串行执行，性能差，很少使用。
1. InnoDB是mysql默认引擎，支持事务
1. MyISAM不支持事务，不支持行锁
1. Memory表类似redis，重启丢失，支持hash索引。
1. innoDb就是b+tree的索引，聚族索引，叶子结点是具体数值，二级索引叶子结点是主键id，所以要索引两次。
1. 分区有很多缺点，比如索引必须建立在分区字段上，否则索引无效。

1. expain出来的信息有10列，分别是id、select_type、table、type、possible_keys、key、key_len、ref、rows、Extra
1. Id 只是一个序号，因为可能有多行。
1. select_type 有simple简单查询，primary最外层查询，连表查询，子查询等等。
1. Table 表名，可能是中间表。
1. Type 很重要，all表示全表扫描，index表示扫全部索引，range表示扫描部分索引，ref代表索引查询，eq_ref 代表主键索引，const常量查询，system只有一行查询，NULL表示不用访问表和索引。
1. possible_keys 可能被使用的索引字段，null表示没有。
1. Key实际使用的索引
1. key_len 索引长度
1. rows 查询结果所需读取总行数
1. Extra 表示查询详细信息,distinct 完美，只查一行。using index,只查索引，using where 整行数据过滤。Using temporary，使用临时表。Using filesort 使用了额外的排序。
1. filtered 存储引擎返回的数据被mysql过滤后，剩下的比例。