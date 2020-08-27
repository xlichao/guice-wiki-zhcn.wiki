# Motivation

Wiring everything together is a tedious part of application development. There
are several approaches to connect data, service, and presentation classes to one
another. To contrast these approaches, we'll write the billing code for a pizza
ordering website:

软件开发中把一切事情拼起来是挺无聊的，目前有多种方法可以将数据，服务，以及*表现类*连起来
，我们写一些预定pizza的代码以说明这些方法。

```java
public interface BillingService {

  /**
   * Attempts to charge the order to the credit card. Both successful and
   * failed transactions will be recorded.
   * 尝试用信用卡支付预定账单，无论是成功和失败的结果都应该记录下来。
   *
   * @return a receipt of the transaction. If the charge was successful, the
   *      receipt will be successful. Otherwise, the receipt will contain a
   *      decline note describing why the charge failed.
   * @return 一个支付收据。如果支付是成功的，收据就会显示成功，反之收据会包含一个
   *      支付为何失败的说明。
   */
  Receipt chargeOrder(PizzaOrder order, CreditCard creditCard);
}
```

Along with the implementation, we'll write unit tests for our code. In the tests
we need a `FakeCreditCardProcessor` to avoid charging a real credit card!

对于这个实现，我们需要写一些单元测试，而在测试过程中，我们需要一个假的信用卡
`FakeCreditCardProcessor`，以避免用真的卡付钱。

## Direct constructor calls 直接新建对象
Here's what the code looks like when we just `new` up the credit card processor
and transaction logger:

如果我们直接在服务代码中`new`一个支付手段和支付日志类的实例：

```java
public class RealBillingService implements BillingService {
  public Receipt chargeOrder(PizzaOrder order, CreditCard creditCard) {
    CreditCardProcessor processor = new PaypalCreditCardProcessor();
    TransactionLog transactionLog = new DatabaseTransactionLog();

    try {
      ChargeResult result = processor.charge(creditCard, order.getAmount());
      transactionLog.logChargeResult(result);

      return result.wasSuccessful()
          ? Receipt.forSuccessfulCharge(order.getAmount())
          : Receipt.forDeclinedCharge(result.getDeclineMessage());
     } catch (UnreachableException e) {
      transactionLog.logConnectException(e);
      return Receipt.forSystemFailure(e.getMessage());
    }
  }
}
```

This code poses problems for modularity and testability. The direct,
compile-time dependency on the real credit card processor means that testing the
code will charge a credit card! It's also awkward to test what happens when the
charge is declined or when the service is unavailable.

这样的代码在模块化和可测试方面比较糟糕。直接在编译时指定对真实信用卡的依赖，意味着测试
的时候将从真实信用卡上扣钱。同时，也难以测试付款被拒绝或者服务不可用的情况。

## Factories 工厂方法

A factory class decouples the client and implementing class. A simple factory
uses static methods to get and set mock implementations for interfaces. A
factory is implemented with some boilerplate code:

一个工厂类能够解耦客户端和实现类。一个简单的工厂类使用静态方法去获得以及设置虚拟接口的
实现，例如下面的代码：

```java
public class CreditCardProcessorFactory {

  private static CreditCardProcessor instance;

  public static void setInstance(CreditCardProcessor processor) {
    instance = processor;
  }

  public static CreditCardProcessor getInstance() {
    if (instance == null) {
      return new SquareCreditCardProcessor();
    }

    return instance;
  }
}
```

In our client code, we just replace the `new` calls with factory lookups:

在我们的客户端代码中，只要简单地将`new`替换成对应地工厂方法：
```java
public class RealBillingService implements BillingService {
  public Receipt chargeOrder(PizzaOrder order, CreditCard creditCard) {
    CreditCardProcessor processor = CreditCardProcessorFactory.getInstance();
    TransactionLog transactionLog = TransactionLogFactory.getInstance();

    try {
      ChargeResult result = processor.charge(creditCard, order.getAmount());
      transactionLog.logChargeResult(result);

      return result.wasSuccessful()
          ? Receipt.forSuccessfulCharge(order.getAmount())
          : Receipt.forDeclinedCharge(result.getDeclineMessage());
     } catch (UnreachableException e) {
      transactionLog.logConnectException(e);
      return Receipt.forSystemFailure(e.getMessage());
    }
  }
}
```

The factory makes it possible to write a proper unit test:

工厂使得写一个恰当地单元测试成为可能：

```java
public class RealBillingServiceTest extends TestCase {

  private final PizzaOrder order = new PizzaOrder(100);
  private final CreditCard creditCard = new CreditCard("1234", 11, 2010);

  private final InMemoryTransactionLog transactionLog = new InMemoryTransactionLog();
  private final FakeCreditCardProcessor processor = new FakeCreditCardProcessor();

  @Override public void setUp() {
    TransactionLogFactory.setInstance(transactionLog);
    CreditCardProcessorFactory.setInstance(processor);
  }

  @Override public void tearDown() {
    TransactionLogFactory.setInstance(null);
    CreditCardProcessorFactory.setInstance(null);
  }

  public void testSuccessfulCharge() {
    RealBillingService billingService = new RealBillingService();
    Receipt receipt = billingService.chargeOrder(order, creditCard);

    assertTrue(receipt.hasSuccessfulCharge());
    assertEquals(100, receipt.getAmountOfCharge());
    assertEquals(creditCard, processor.getCardOfOnlyCharge());
    assertEquals(100, processor.getAmountOfOnlyCharge());
    assertTrue(transactionLog.wasSuccessLogged());
  }
}
```

This code is clumsy. A global variable holds the mock implementation, so we need
to be careful about setting it up and tearing it down. Should the `tearDown`
fail, the global variable continues to point at our test instance. This could
cause problems for other tests. It also prevents us from running multiple tests
in parallel.

但是这个代码有点粗糙。一个全局变量存了虚拟的实现，因此我们需要小心地在测试开始和结束时
设置它。如果`tearDown`没有执行成功，那么这个全局变量会继续影响别的测试，可能会导致别
地测试出现一些问题。同时，全局变量的存在不允许同时并行运行多个测试。

But the biggest problem is that the dependencies are *hidden in the code*. If we
add a dependency on a `CreditCardFraudTracker`, we have to re-run the tests to
find out which ones will break. Should we forget to initialize a factory for a
production service, we don't find out until a charge is attempted. As the
application grows, babysitting factories becomes a growing drain on
productivity.

不过最大的问题是类之间的依赖是*隐藏在代码之下的*。如果我们新增了一个依赖，如
`CreditCardFraudTracker`，我们需要重新检查是否会导致一些测试失败。假如我们在一个生产
服务中忘记初始化工厂了，那么直到第一笔订单产生时我们才会发现。随着应用的增长，维护所有
工厂会逐渐拖累生产力。

Quality problems will be caught by QA or acceptance tests. That may be
sufficient, but we can certainly do better.

质量问题能够被QA或者测试发现，可能这是足够的，但是肯定有更好的手段。

## Dependency Injection 依赖注入

Like the factory, dependency injection is just a design pattern. The core
principle is to *separate behaviour from dependency resolution*. In our example,
the `RealBillingService` is not responsible for looking up the `TransactionLog`
and `CreditCardProcessor`. Instead, they're passed in as constructor parameters:

就像工厂模式一样，依赖注入也是一个设计模式。其核心原则是*分离依赖的使用和查找*。在我们
的例子中，`RealBillingService`不应该负责去查找`TransactionLog`以及
`CreditCardProcessor`。 而是作为构建参数传进去。

```java
public class RealBillingService implements BillingService {
  private final CreditCardProcessor processor;
  private final TransactionLog transactionLog;

  public RealBillingService(CreditCardProcessor processor,
      TransactionLog transactionLog) {
    this.processor = processor;
    this.transactionLog = transactionLog;
  }

  public Receipt chargeOrder(PizzaOrder order, CreditCard creditCard) {
    try {
      ChargeResult result = processor.charge(creditCard, order.getAmount());
      transactionLog.logChargeResult(result);

      return result.wasSuccessful()
          ? Receipt.forSuccessfulCharge(order.getAmount())
          : Receipt.forDeclinedCharge(result.getDeclineMessage());
     } catch (UnreachableException e) {
      transactionLog.logConnectException(e);
      return Receipt.forSystemFailure(e.getMessage());
    }
  }
}
```

We don't need any factories, and we can simplify the testcase by removing the
`setUp` and `tearDown` boilerplate:

在不使用工厂之后，我们可以从测试代码中去除`setUp` 和 `tearDown`：

```java
public class RealBillingServiceTest extends TestCase {

  private final PizzaOrder order = new PizzaOrder(100);
  private final CreditCard creditCard = new CreditCard("1234", 11, 2010);

  private final InMemoryTransactionLog transactionLog = new InMemoryTransactionLog();
  private final FakeCreditCardProcessor processor = new FakeCreditCardProcessor();

  public void testSuccessfulCharge() {
    RealBillingService billingService
        = new RealBillingService(processor, transactionLog);
    Receipt receipt = billingService.chargeOrder(order, creditCard);

    assertTrue(receipt.hasSuccessfulCharge());
    assertEquals(100, receipt.getAmountOfCharge());
    assertEquals(creditCard, processor.getCardOfOnlyCharge());
    assertEquals(100, processor.getAmountOfOnlyCharge());
    assertTrue(transactionLog.wasSuccessLogged());
  }
}
```

Now, whenever we add or remove dependencies, the compiler will remind us what
tests need to be fixed. The dependency is *exposed in the API signature*.

现在，即使增删依赖，编译器会提醒我们需要修改的测试代码，因此可以说依赖已经*暴露于API签名*

Unfortunately, now the clients of `BillingService` need to lookup its
dependencies. We can fix some of these by applying the pattern again! Classes
that depend on it can accept a `BillingService` in their constructor. For
top-level classes, it's useful to have a framework. Otherwise you'll need to
construct dependencies recursively when you need to use a service:

不幸的是，现在`BillingService`作为客户端需要去查询它的依赖，我们可以再用一些模式去优化
。使用`BillingService`的类需要在自身的构造方法中接受这些依赖并初始化。对于顶层的入口类
而言，如果能够用一个框架的话就比较方便，否则你需要逐个逐个初始化所有依赖，才能使用服务。

```java
  public static void main(String[] args) {
    CreditCardProcessor processor = new PaypalCreditCardProcessor();
    TransactionLog transactionLog = new DatabaseTransactionLog();
    BillingService billingService
        = new RealBillingService(processor, transactionLog);
    ...
  }
```

## Dependency Injection with Guice 基于Guice的依赖注入

The dependency injection pattern leads to code that's modular and testable, and
Guice makes it easy to write. To use Guice in our billing example, we first need
to tell it how to map our interfaces to their implementations. This
configuration is done in a Guice module, which is any Java class that implements
the `Module` interface:

依赖注入模式使得代码可模块化及可测试，同时，Guice使依赖注入容易表达。在我们的付费服务例子
中使用Guice，我们首先需要告诉它如何将接口和其实现连接起来。这一设置在Guice的module中表达
，即任意的实现了`Module`的Java类。

```java
public class BillingModule extends AbstractModule {
  @Override
  protected void configure() {
    bind(TransactionLog.class).to(DatabaseTransactionLog.class);
    bind(CreditCardProcessor.class).to(PaypalCreditCardProcessor.class);
    bind(BillingService.class).to(RealBillingService.class);
  }
}
```

We add `@Inject` to `RealBillingService`'s constructor, which directs Guice to
use it. Guice will inspect the annotated constructor, and lookup values for each
parameter.

我们将`@Inject` 加入到 `RealBillingService` 的构造函数中，告诉Guice如何初始化该类。
Guice会查看标注了的构造函数，并且为它的每个参数查询对应的对象。

```java
public class RealBillingService implements BillingService {
  private final CreditCardProcessor processor;
  private final TransactionLog transactionLog;

  @Inject
  public RealBillingService(CreditCardProcessor processor,
      TransactionLog transactionLog) {
    this.processor = processor;
    this.transactionLog = transactionLog;
  }

  public Receipt chargeOrder(PizzaOrder order, CreditCard creditCard) {
    try {
      ChargeResult result = processor.charge(creditCard, order.getAmount());
      transactionLog.logChargeResult(result);

      return result.wasSuccessful()
          ? Receipt.forSuccessfulCharge(order.getAmount())
          : Receipt.forDeclinedCharge(result.getDeclineMessage());
     } catch (UnreachableException e) {
      transactionLog.logConnectException(e);
      return Receipt.forSystemFailure(e.getMessage());
    }
  }
}
```

Finally, we can put it all together. The `Injector` can be used to get an
instance of any of the bound classes.

最终，我们将所有代码组合起来，`Injector`可以用于获取任意绑定了的类的实例。

```java
  public static void main(String[] args) {
    Injector injector = Guice.createInjector(new BillingModule());
    BillingService billingService = injector.getInstance(BillingService.class);
    ...
  }
```

[Getting started](GettingStarted) explains how this all works.

[Getting started 开始使用](GettingStarted) 解释了以上的原理.