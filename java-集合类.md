主要分为List，Set，Map，少众的还有queue，stack。
set就是map的结构，不过值为空。 hashSet就是hashMap，值为空。
linkedHashSet 就是 用指针把值都串起来了，能快速遍历。
queue就是一个队列，deque是一个双端队列。
vector是一个比较老的集合了。
数据结构都可以为null
weakHashMap和hashmap的区别就是，它是一个弱引用。
https://www.cnblogs.com/gjfbk/p/9072949.html
concurrenthashmap 1.7是两级hash完成的，读用volatile，写只对片区加锁，统计size，是尝试每个片区count累加，先不加锁两次统计，发现问题再加锁。
concurrenthashmap 对于1.8的改动，主要是把同键的链表替换成了红黑树，然后把分段加锁去掉了。用sync替换了retreenlock https://blog.csdn.net/qq_38983577/article/details/81986220
BlockingQueue 阻塞队列，意思是，当队列满了，入队列操作会等待队列空，当队列空了，出队列操作会等待队列满，常用与生产者和消费者场景。
CopyOnWriteList 和 CopyOnWriteSet 都是支持并发的数据结果，实现原理就是写的时候复制一份，写完了再改回去。