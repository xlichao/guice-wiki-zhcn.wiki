# Provider Bindings
# 提供者绑定

## Provider Bindings

When your `@Provides` methods start to grow complex, you may consider moving
them to a class of their own. The provider class implements Guice's `Provider`
interface, which is a simple, general interface for supplying values:

当你的`@Provides`逐渐变得复杂，你可能会考虑将它们放到一个类中。而Guice 提供了一个
简单，通用的`Provider`接口，用于提供对象实例。

```java
public interface Provider<T> {
  T get();
}
```

Our provider implementation class has dependencies of its own, which it receives
via its `@Inject`-annotated constructor. It implements the `Provider` interface
to define what's returned with complete type safety:

我们的提供者实现类有它自身的依赖，通过被 `@Inject` 注解的构造方法接受依赖。因此，通过
实现`Provider`定义返回值的话是完全类型安全的：


```java
public class DatabaseTransactionLogProvider implements Provider<TransactionLog> {
  private final Connection connection;

  @Inject
  public DatabaseTransactionLogProvider(Connection connection) {
    this.connection = connection;
  }

  public TransactionLog get() {
    DatabaseTransactionLog transactionLog = new DatabaseTransactionLog();
    transactionLog.setConnection(connection);
    return transactionLog;
  }
}
```

Finally we bind to the provider using the `.toProvider` clause:

最后可以使用`.toProvider`来绑定一波：

```java
public class BillingModule extends AbstractModule {
  @Override
  protected void configure() {
    bind(TransactionLog.class)
        .toProvider(DatabaseTransactionLogProvider.class);
  }
}
```

If your providers are complex, be sure to test them!

如果提供者比较复杂，记得测试一下！

## Throwing Exceptions

Guice does not allow exceptions to be thrown from Providers. The Provider
interface does not allow for checked exception to be thrown. RuntimeExceptions
may be wrapped in a `ProvisionException` or `CreationException` and may prevent
your `Injector` from being created. If you need to throw an exception for some
reason, you may want to use the
[ThrowingProviders extension](ThrowingProviders).

Guice并不允许在提供者里面抛出异常，提供者接口并不允许抛出checked异常，而
RuntimeExceptions会被包装成`ProvisionException` or `CreationException`，并且可能
会阻止你的注入器创建过程。如果你真的需要抛出一个异常，你可以看看
[ThrowingProviders 扩展](ThrowingProviders).