1. 双亲委派机制，就是说classloader加载一个类的时候，先往上，找能加载的父类加载，父类不能加载才子类，这样保证类似Object这样的类都是同一个。
1. Class.forName vs ClassLoader.loadClass
1. 这两个方法都可以用来加载目标类，它们之间有一个小小的区别，那就是 Class.forName() 方法可以获取原生类型的 Class，而 ClassLoader.loadClass() 则会报错。