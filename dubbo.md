1.  dubbo主页 http://dubbo.apache.org/zh-cn/docs/user/references/xml/dubbo-service.html
1.  dubbo失败后的策略，快速失败，快速重试，忽略等等
1.  dubbo的负载均衡算法，随机，轮询，最少调用量
1.  dubbo的线程模型，固定线程数，是否启用新线程执行，还是在原有线程上执行。
1.  dubbo可以直连服务调用方。
1.  dubbo可以配置只注册服务，不调用服务，也可以配置只调用服务，不注册服务。
1.  dubbo可以配置不同协议，有dubbo协议，rmi协议，hession协议等等。
1.  dubbo可以配置多个注册中心，然后将任意一个服务注册到任意一个注册中心上，消费同理。
1.  dubbo的服务可以用group区分
1.  dubbo的服务可以用版本号区分，用于不兼容版本发布时。
1.  dubbo还可以合并不同group的结果，一起返回。
1.  dubbo可以@notnull，@min之类的验证参数，可以配置的客户端或者服务端
1.  dubbo缓存用的lru方式，默认缓存大小1000. 不建议使用，实时性有问题。
1.  dubbo很牛逼的泛化调用，只要知道接口包名，类名，以及方法名就可以调用，返回结果都是map。
1.  dubbo牛逼的泛化实现，对任意方法名，任意参数都可以实现。
1.  dubbo回声测试，可以测试所有服务是否正常，所有服务默认都实现了EchoService 接口。
1.  dubbo的上下文获取，RpcContext，记录的是最新调用者的数据。
1.  RpcContext 上的 setAttachment可以用来隐士传参
1.  dubbo基于nio的可以实现异步调用。
1.  dubbo的执行也可以是异步的。
1.  dubbo可以本地自己调用自己，好处是会执行filter方法。
1.  dubbo可以定义回调参数，客户端执行后开始回调。
1.  dubbo可以添加方式调用前，调用后，出现异常时的执行方法，类似spring AOP。
1.  客户端可以做容错，做代理，调用失败以后解决异常问题。
1.  dubbo可以mock，当服务端不可用时，返回一个自定义值。
1.  dubbo可以延迟暴露服务，用于服务端初始化预热。
1.  dubbo可以控制并发数，还可以控制连接数
1.  dubbo可以控制令牌验证，防止客户端绕开注册中心，直连服务端
1.  dubbo可以客户端配置路由规则，比如host!=222.123.12.12，来过滤一部分服务端
1.  dubbo可以在注册中心动态修改配置，这样来临时屏蔽某些不可用服务。
1.  dubbo可以优雅停机，就是不发起接受新服务，然后静等现有服务结束或超时。
1.  dubbo不需要别的容器，只需要执行这个方法就可以启动服务 org.apache.dubbo.container.Main
1.  dubbo不支持分布式事务。dubbo可以自动到处jstack堆栈。
1.  dubbo filter就是一个类似spring aop的东西。就是装饰器模式。