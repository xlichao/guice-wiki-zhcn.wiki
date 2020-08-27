# Constructor Bindings
# 构造方法绑定

_New in Guice 3.0_
_在Guice 3.0中引入_

Occasionally it's necessary to bind a type to an arbitrary constructor. This
comes up when the `@Inject` annotation cannot be applied to the target
constructor: either because it is a third party class, or because _multiple_
constructors that participate in dependency injection.
[@Provides methods](ProvidesMethods) provide the best solution to this problem!
By calling your target constructor explicitly, you don't need reflection and its
associated pitfalls. But there are limitations of that approach: manually
constructed instances do not participate in [AOP](AOP).

偶尔需要将类型绑定到某一个任意的构造函数。例如对于一个没有原代码的第三方类，或者因为
_多个_ 构造方法都参与了构造过程，这些情况下是无法将`@Inject`注解到对应的构造方法的。
[@Provides 方法](ProvidesMethods)提供了这些情况的最佳解决方案。通过显式调用目标
构造方法，你不需要引入反射或者陷阱之类的事情。不过这种方法仍然具有一定的局限性：
手动构造的实例在AOP中并不会参与进来。

To address this, Guice has `toConstructor()` bindings. They require you to
reflectively select your target constructor and handle the exception if that
constructor cannot be found:

为了解决这个问题，Guice引入了 `toConstructor()` 绑定，这要求你利用反射去选择你的目标
构造方法，并且需要处理找不到该方法的异常。

```java
public class BillingModule extends AbstractModule {
  @Override
  protected void configure() {
    try {
      bind(TransactionLog.class).toConstructor(
          DatabaseTransactionLog.class.getConstructor(DatabaseConnection.class));
    } catch (NoSuchMethodException e) {
      addError(e);
    }
  }
}
```

In this example, the `DatabaseTransactionLog` must have a constructor that takes
a single `DatabaseConnection` parameter. That constructor does not need an
`@Inject` annotation. Guice will invoke that constructor to satisfy the binding.

在这个例子中，`DatabaseTransactionLog`必须带有一个仅接受一个 `DatabaseConnection`
的构造方法。这个构造方法并不需要被`@Inject`注解，Guice将调用该构造方法以满足绑定。

Each `toConstructor()` binding is scoped independently. If you create multiple
singleton bindings that target the same constructor, each binding yields its own
instance.

每一个`toConstructor()`都带有独立的作用域，如果你创建了针对相同构造方法的多个单例绑定，
每个绑定会返回它自身的实例。
（如何理解？）