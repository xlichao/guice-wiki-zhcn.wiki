# Untargeted Bindings
# 无目的绑定

_Creating bindings that don't have targets_

_创建一个没有目标的绑定_

You may create bindings without specifying a target. This is most useful for
concrete classes and types annotated by either `@ImplementedBy` or
`@ProvidedBy`. An untargetted binding informs the injector about a type, so it
may prepare dependencies eagerly. Untargetted bindings have no _to_ clause, like
so:

你可能会想创建一个没有指定目标的绑定，一般来说对于被`@ImplementedBy`或者`@ProvidedBy`
注解的实体类和类型可能是比较有用的。一个没有目标的绑定会通知注入器关于类型的信息，因此注入器
可能会尽快准备好依赖。无目标绑定在绑定过程中不调用`to()`，如：

```java
    bind(MyConcreteClass.class);
    bind(AnotherConcreteClass.class).in(Singleton.class);
```

When specifying binding annotations, you must still add the target binding, even
it is the same concrete class. For example:

当指定一个绑定注解时，你必须指定绑定的目标，即使目标是相同的实体类：

```java
    bind(MyConcreteClass.class)
        .annotatedWith(Names.named("foo"))
        .to(MyConcreteClass.class);
    bind(AnotherConcreteClass.class)
        .annotatedWith(Names.named("foo"))
        .to(AnotherConcreteClass.class)
        .in(Singleton.class);
```

Untargeted bindings are often used to register a type in a `Module` to ensure
that Guice is aware of the type. Registering those types is required to make
them eligible for injection when [JIT](JustInTimeBindings) is disabled.

无目标绑定通常用于在模块中注册一个类型，以确保Guice知道这个类型的存在。
注册这些类型以使它们准备好被注入，在JIT绑定被关闭的时候是必须的。
