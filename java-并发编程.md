1. volatile 内存可见的意思，跳过了寄存器缓存。
1. synchronized 同步的意思，加锁。
1. AQS AbstractQueuedSynchronizer 同步器，它是锁和其他组件的基础，用fifo队列来进行锁获取和释放。
1. 独占锁 mutex 可以限定最多等待多少时间，功能比synchronized强大。非可重入的，再次调用会被自己锁住。
1. Unsafe 硬件级别的原子操作，未来可能无法使用。
1. 可重入锁 ReentrantLock 不会被自己锁住。
1. 读写锁 ReentrantReadWriteLock 可以允许多个线程同时读。有人读，可以读，不能写；有人写，不能读，不能写；可以锁降级，不能锁升级，就是如果拿到写锁，可以获取读锁，然后释放写锁，反之则不行。
1. condition 是由lock创建的，可以看成是一个锁分成了多个小锁。
1. fork和join 用于分派工作，汇总结果，fork是启动子线程，join是等待子线程的执行结果。
1. AtomicBoolean Integer Long 是三个原子操作类，都是用Unsafe类的cas方式实现的。
1. countDownLantch就是大家吃饭，等你们吃完了主线程去刷碗，cyclicBarrair就是大家人齐了才能吃饭。
![](https://www.processon.com/view/link/5ead047af346fb177ba56ba9)

