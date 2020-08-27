# @Provides Methods

## `@Provides` methods

When you need code to create an object, use an `@Provides` method. The method
must be defined within a module, and it must have an `@Provides` annotation. The
method's return type is the bound type. Whenever the injector needs an instance
of that type, it will invoke the method.

如果你需要一些额外的代码来创建一个对象，使用一个`@Provides`方法。这个方法必须在Guice
模块里面定义，并且必须带有`@Provides`注解。这个方法的返回值就是绑定的类型，在注入器需要
一个该类型的实例时，它会调用这个方法。

```java
public class BillingModule extends AbstractModule {
  @Override
  protected void configure() {
    ...
  }

  @Provides
  TransactionLog provideTransactionLog() {
    DatabaseTransactionLog transactionLog = new DatabaseTransactionLog();
    transactionLog.setJdbcUrl("jdbc:mysql://localhost/pizza");
    transactionLog.setThreadPoolSize(30);
    return transactionLog;
  }
}
```

### With Binding Annotation
### 和绑定注解一起用

If the `@Provides` method has a binding annotation like `@PayPal` or
`@Named("Checkout")`, Guice binds the annotated type. Dependencies can be passed
in as parameters to the method. The injector will exercise the bindings for each
of these before invoking the method.

如果`@Provides`方法带有一个绑定注解，例如`@PayPal`或者`@Named("Checkout")`，Guice会
绑定到这个注解了的类型。依赖可以作为参数传给这个方法。注入器在调用该方法前会执行这些绑定
。

```java
  @Provides @PayPal
  CreditCardProcessor providePayPalCreditCardProcessor(
      @Named("PayPal API key") String apiKey) {
    PayPalCreditCardProcessor processor = new PayPalCreditCardProcessor();
    processor.setApiKey(apiKey);
    return processor;
  }
```

## Throwing Exceptions
## 抛出异常

Guice does not allow exceptions to be thrown from Providers. Exceptions thrown
by `@Provides` methods will be wrapped in a `ProvisionException`. It is bad
practice to allow any kind of exception to be thrown -- runtime or checked --
from an `@Provides` method. If you need to throw an exception for some reason,
you may want to use the [ThrowingProviders extension](ThrowingProviders)
`@CheckedProvides` methods.

Guice并不允许在提供者里面抛出异常。在`@Provides`方法中抛出的异常会被包装成
`ProvisionException`。允许`@Provides`方法里面抛任意异常，无论是
 -- runtime or checked --都不是一个好的做法。如果你因为什么原因，想抛一个异常的话，
 你可能会想用[ThrowingProviders 扩展](ThrowingProviders)以及`@CheckedProvides`。
