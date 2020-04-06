![](https://upload-images.jianshu.io/upload_images/13587608-7ced95a31c934e65?imageMogr2/auto-orient/strip|imageView2/2/format/webp)
https://www.jianshu.com/p/734cf729d77b
1. 一个topic分为多个partition，每个consumer group里有多个consumer，共同消费所有partition
1. Kafka提供的是“At least once”模型，消息offset可以有zookeeper指定，也可以由consumer指定。
1. kafka不记录消息状态，只记录offset。由消费者去记录是否成功消费。
1. kafka的消息是顺序io，持久化到磁盘。单机100k每秒的消息。也就是10万级。
1. kafka的消息长久保留。便于多次消费。
1. kafka支持批量发送消息，批量消费消息，只返回offset，没有ack，可能会丢消息。
1. kafka消息在partition里是有序的。
1. kafka通过扩展partition可以极大的增加吞吐量。
1. Broker：Kafka节点，一个Kafka节点就是一个broker，多个broker可以组成一个Kafka集群。
1. Topic：一类消息，消息存放的目录即主题，例如page view日志、click日志等都可以以topic的形式存在，Kafka集群能够同时负责多个topic的分发。
1. Partition：topic物理上的分组，一个topic可以分为多个partition，每个partition是一个有序的队列
1. Segment：partition物理上由多个segment组成，每个Segment存着message信息
1. Producer : 生产message发送到topic
1. Consumer : 订阅topic消费message, consumer作为一个线程来消费
1. 在kafka中,partition中的消息只有一个consumer在消费,且不存在消息状态的控制,也没有复杂的消息确认机制,可见kafka broker端是相当轻量级的.
1. kafka可以设置最少一次和最多一次，push到consumer后立即修改offset就是最多一次，等到consumer反馈offset后在记录就是最少一次。
1. kafka的消息备份是基于partition的，即一个主partition对应多个副partition，不同partition放在不同broker上。
1. Producer端使用zookeeper用来"发现"broker列表,以及和Topic下每个partition leader建立socket连接并发送消息.
1. Consumer端使用zookeeper用来注册consumer信息,其中包括consumer消费的partition列表等,同时也用来发现broker列表,并和partition leader建立socket连接,并获取消息。
![image](http://upload-images.jianshu.io/upload_images/13587608-31ec6569005cb495?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
1. segment file组成：由2大部分组成，分别为index file和data file，此2个文件一一对应，成对出现，后缀".index"和“.log”分别表示为segment索引文件、数据文件.
1. segment文件命名规则：partion全局的第一个segment从0开始，后续每个segment文件名为上一个全局partion的最大offset(偏移message数)。数值最大为64位long大小，19位数字字符长度，没有数字用0填充。
1. 副本分配算法如下：
1. 将所有N Broker和待分配的i个Partition排序.
1. 将第i个Partition分配到第(i mod n)个Broker上.
1. 将第i个Partition的第j个副本分配到第((i + j) mod n)个Broker上.
1. 不是严格的JMS， 因此kafka对消息的重复、丢失、错误以及顺序型没有严格的要求。（这是与AMQ最大的区别）
1. Kafka提供了两套consumer api，分为high-level api和sample-api。Sample-api 是一个底层的API 
1. 发布者每次可发布多条消息（将消息加到一个消息集合中发布）， consumer每次迭代消费一条消息。