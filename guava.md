1. Optional<T> 用来处理null问题。
1. checkArgument 用来条件判断，不满足会抛出异常
1. Objects.equal(null, null);可以满足null对象的比对。
1. Ordering.natural().nullsFirst().onResultOf(new Function<Foo, String>(){}) 用于排序。
1. Throwables.propagate() 主要用于控制，对于不同的异常做不同处理。