# Injecting Providers
# 注入提供者

With normal dependency injection, each type gets exactly *one instance* of each
of its dependent types. The `RealBillingService` gets one `CreditCardProcessor`
and one `TransactionLog`. Sometimes you want more than one instance of your
dependent types. When this flexibility is necessary, Guice binds a provider.
Providers produce a value when the `get()` method is invoked:

对于普通的依赖注入，每个类型都拿到它依赖类型的具体*一个实例*。例如， 
`RealBillingService` 拿到一个 `CreditCardProcessor` 以及一个 `TransactionLog`。
有时候你想拿多几个实例，若需要这种灵活性的话，Guice 绑定了一个提供者 provider，当
它的 `get()` 被调用的时候，会返回一个对象。

```java
public interface Provider<T> {
  T get();
}
```

The provider's type is _parameterized_ to differentiate a
`Provider<TransactionLog>` from a `Provider<CreditCardProcessor>`. Wherever you
inject a value you can inject a provider for that value.

提供者的类型是 _参数化的_ ，例如`Provider<TransactionLog>` 以及
 `Provider<CreditCardProcessor>` 。当你需要注入一个对象的时候，你可以注入提供者拿到
 这个对象。

```java
public class RealBillingService implements BillingService {
  private final Provider<CreditCardProcessor> processorProvider;
  private final Provider<TransactionLog> transactionLogProvider;

  @Inject
  public RealBillingService(Provider<CreditCardProcessor> processorProvider,
      Provider<TransactionLog> transactionLogProvider) {
    this.processorProvider = processorProvider;
    this.transactionLogProvider = transactionLogProvider;
  }

  public Receipt chargeOrder(PizzaOrder order, CreditCard creditCard) {
    CreditCardProcessor processor = processorProvider.get();
    TransactionLog transactionLog = transactionLogProvider.get();

    /* use the processor and transaction log here */
    /* 以下可以开始使用支付和日志服务 有点像工厂？*/
  }
}
```

For every binding, annotated or not, the injector has a built-in binding for its
provider.

对于每个绑定，无论是否被标注了，注入器都持有一个针对它们提供者的内置绑定。

## Providers for multiple instances
## 输出多个实例的提供者

Use providers when you need multiple instances of the same type. Suppose your
application saves a summary entry and a details when a pizza charge fails. With
providers, you can get a new entry whenever you need one:

当你需要同一个类型的多个实例时，你需要一个提供者。假设你的应用在pizza支付失败时需要能够
保存简要的说明以及细节，使用提供者，无论你什么时候需要，都可以拿到一个新的记录入口。
（没看出来为什么不能用logFileProvider的单个实例）

```java
public class LogFileTransactionLog implements TransactionLog {

  private final Provider<LogFileEntry> logFileProvider;

  @Inject
  public LogFileTransactionLog(Provider<LogFileEntry> logFileProvider) {
    this.logFileProvider = logFileProvider;
  }

  public void logChargeResult(ChargeResult result) {
    LogFileEntry summaryEntry = logFileProvider.get();
    summaryEntry.setText("Charge " + (result.wasSuccessful() ? "success" : "failure"));
    summaryEntry.save();

    if (!result.wasSuccessful()) {
      LogFileEntry detailEntry = logFileProvider.get();
      detailEntry.setText("Failure result: " + result);
      detailEntry.save();
    }
  }
```

## Providers for lazy loading
## 针对延迟加载的提供者

If you've got a dependency on a type that is particularly *expensive to
produce*, you can use providers to defer that work. This is especially useful
when you don't always need the dependency:

如果你依赖于一个 *初始化很耗时* 的类型，你可以使用提供者推迟一下，尤其是你不是每次都要
调这个依赖的时候。
（例如下面的例子，只在支付失败的时候会记录到数据库）

```java
public class DatabaseTransactionLog implements TransactionLog {

  private final Provider<Connection> connectionProvider;

  @Inject
  public DatabaseTransactionLog(Provider<Connection> connectionProvider) {
    this.connectionProvider = connectionProvider;
  }

  public void logChargeResult(ChargeResult result) {
    /* only write failed charges to the database */
    if (!result.wasSuccessful()) {
      Connection connection = connectionProvider.get();
    }
  }
```

## Providers for Mixing Scopes
## 在混合作用域中使用提供者

Directly injecting an object with a _narrower_ scope usually causes unintended
behavior in your application. In the example below, suppose you have a singleton
`ConsoleTransactionLog` that depends on the request-scoped current user. If you
were to inject the user directly into the `ConsoleTransactionLog` constructor,
the user would only be evaluated once for the lifetime of the application. This
behavior isn't correct because the user changes from request to request.
Instead, you should use a Provider. Since Providers produce values on-demand,
they enable you to mix scopes safely:

直接注入一个具有 _较窄_ 作用域的对象通常会导致一些奇怪的结果。在下面的例子中，假设你有
一个单例的 `ConsoleTransactionLog` 依赖于当前用户的请求作用域。如果你希望将用户对象
直接注入到 `ConsoleTransactionLog` 的构造函数中，在应用的整个生命周期里面，这个用户
就只会被执行一次。但是用户在不同的请求中肯定是变化的，因此这个表现必然不正确，相反，你
应该考虑使用一个提供者，因为它只在需要的时候才产生对象的对象，这样你可以安全地在不同的
作用域中使用用户对象。

```java
@Singleton
public class ConsoleTransactionLog implements TransactionLog {

  private final AtomicInteger failureCount = new AtomicInteger();
  private final Provider<User> userProvider;

  @Inject
  public ConsoleTransactionLog(Provider<User> userProvider) {
    this.userProvider = userProvider;
  }

  public void logConnectException(UnreachableException e) {
    failureCount.incrementAndGet();
    User user = userProvider.get();
    System.out.println("Connection failed for " + user + ": " + e.getMessage());
    System.out.println("Failure count: " + failureCount.incrementAndGet());
  }
```
