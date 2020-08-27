# Instance Bindings
# 实例绑定

You can bind a type to a specific instance of that type. This is usually only
useful for objects that don't have dependencies of their own, such as value
objects:

你可以绑定一个类型到该类型的某个确定实例。这一般仅在这个对象没有任何依赖的时候才用，例如
值对象：

```java
    bind(String.class)
        .annotatedWith(Names.named("JDBC URL"))
        .toInstance("jdbc:mysql://localhost/pizza");
    bind(Integer.class)
        .annotatedWith(Names.named("login timeout seconds"))
        .toInstance(10);
```

Avoid using `.toInstance` with objects that are complicated to create, since it
can slow down application startup. You can use an `@Provides` method instead.

避免将`.toInstance`用于创建较为复杂的对象，因为这会降低启动速度，这种情况请使用
`@Provides`替代。

You can also bind constants using `bindConstant`:

你也可以使用`bindConstant`来绑定常量：

```java
  bindConstant()
      .annotatedWith(HttpPort.class)
      .to(8080);
```

`bindConstant` is a shortcut to bind primitive types and other constant types
like `String`, enum and `Class`.

`BindConstant`是绑定原始类型和其他常量类型（如`String`，`enum`和`Class`）的快捷方式。
// 原始类型是Java中相对于引用类型的概念