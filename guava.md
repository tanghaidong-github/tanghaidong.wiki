https://ifeve.com/google-guava/
1. Optional<T> 用来处理null问题。
1. checkArgument 用来条件判断，不满足会抛出异常
1. Objects.equal(null, null);可以满足null对象的比对。
1. Ordering.natural().nullsFirst().onResultOf(new Function<Foo, String>(){}) 用于排序。
1. Throwables.propagate() 主要用于控制，对于不同的异常做不同处理。
1. ImmutableSet 属于不可变集合。
1. Multiset 统计每个key出现的次数。
1. Multimap 就是Map<K, List<V>>。
1. BiMap是一个双向映射map，value要求唯一。等价于Map<String, Integer> nameToId; Map<Integer, String> idToName;
1. Table等价于Map<FirstName, Map<LastName, Person>();非常类似一个数据库表，有行有列。
1. ClassToInstanceMap,通过类获取类实例，感觉单例模式比较有用。
1. 比较方便的够造一个list， List<String> theseElements = Lists.newArrayList("alpha", "beta", "gamma");
1. Lists.partition(List, int) 可以将list拆分成多个子list
1. Sets.difference(Set, Set) 比对两个set的不同值。Maps.difference(Map, Map)。
1. ListenableFuture 可以在异步执行的时候注册回调函数。
1. Joiner joiner = Joiner.on("; ").skipNulls(); return joiner.join("Harry", null, "Ron", "Hermione");连接字符串
1. Splitter 可以按照正则拆分，可以按照固定长度拆分，功能更强大。
1. CharMatcher 字符匹配器，可以只保留数字等等。
1. bytes = string.getBytes(Charsets.UTF_8);Charsets不容易出错
1. List.indexOf（） 返回首次出现的地方。
1. UnsignedInts和UnsignedLongs无符号数据支持
1. Range.closed(1, 4).containsAll(Ints.asList(1, 2, 3));判断一个区间是否包含指定的数值。
1. ContiguousSet.create(Range.greaterThan(0), DiscreteDomain.integers());离散域即某种类型的全部值。
1. Files.asByteSource(File)，Files.asCharSource(File, Charset)，文件读取方法。
1. HashFunction 同样是hashcode，这个方法比原生的防碰撞等级高。
1. Maths方法可以控制溢出，可以算最大公约数，
