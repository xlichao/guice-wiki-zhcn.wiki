# Injections
# 注入

_How Guice initializes your objects Guice是如何初始化你的对象_

The dependency injection pattern separates behaviour from dependency resolution.
Rather than looking up dependencies directly or from factories, the pattern
recommends that dependencies are passed in. The process of setting dependencies
into an object is called *injection*.

依赖注入模式分开了依赖解析和依赖使用的过程。相对于直接从各个工厂寻找依赖实例，该模式推荐
依赖是直接传入构造方法的。设置一个对象中所有依赖的过程称为 *注入*。

## Constructor Injection 
## 构造方法注入

Constructor injection combines instantiation with injection. To use it, annotate
the constructor with the `@Inject` annotation. This constructor should accept
class dependencies as parameters. Most constructors will then assign the
parameters to final fields.

构造方法注入结合注入过程和实例化过程。只需要在构造方法上注解 `@Inject` 即可使用。该构造
方法应该将依赖作为参数接受进来，大部分构造方法会将参数放到类属性中。（或者是不可变的字段）

```java
public class RealBillingService implements BillingService {
  private final CreditCardProcessor processorProvider;
  private final TransactionLog transactionLogProvider;

  @Inject
  public RealBillingService(CreditCardProcessor processorProvider,
      TransactionLog transactionLogProvider) {
    this.processorProvider = processorProvider;
    this.transactionLogProvider = transactionLogProvider;
  }
```

If your class has no `@Inject`-annotated constructor, Guice will use a public,
no-arguments constructor if it exists. Prefer the annotation, which documents
that the type participates in dependency injection.

如果你的类缺乏被 `@Inject` 注解的构造方法，Guice会使用一个public的无参数构造方法，
前提是该方法存在。有注解是更好的，能够明确表示参与依赖注入的类型。

Constructor injection works nicely with unit testing. If your class accepts all
of its dependencies in a single constructor, you won't accidentally forget to
set a dependency. When a new dependency is introduced, all of the calling code
conveniently breaks! Fix the compile errors and you can be confident that
everything is properly wired up.

构造方法注入对单元测试非常友好。如果你的类在单一的构造函数中接受所有依赖的实例，你是不会
偶然忘记初始化某一个依赖的。如果引入了一个新的依赖，所有的调用都会在编译时报错，因此你可
以确认将所有东西都连到一起了。

## Method Injection 
## 方法注入

**WARNING**: Method injection implies that the class being injected into is
mutable, which should be avoided in general. So prefer
[constructor injection](#constructor-injection) over method injection.

**警告**： 方法注入的过程是静默的，大部分情况都应该避免使用，应该考虑构造函数注入。

Guice can inject methods that have the `@Inject` annotation. Dependencies take
the form of parameters, which the injector resolves before invoking the method.
Injected methods may have any number of parameters, and the method name does not
impact injection.

Guice 能够注入带有 `@Inject` 注解的方法，根据参数读取依赖的类型，并在调用方法之前解析
并初始化依赖。注入方法可以带有任意数量的参数，方法名对注入没有影响。

```java
public class PayPalCreditCardProcessor implements CreditCardProcessor {

  private static final String DEFAULT_API_KEY = "development-use-only";

  private String apiKey = DEFAULT_API_KEY;

  @Inject
  public void setApiKey(@Named("PayPal API key") String apiKey) {
    this.apiKey = apiKey;
  }
```

## Field Injection
## 字段注入

**WARNING**: Same as [method injection](#method-injection), field injection
implies that the class being injected into is mutable, which should be avoided
in general. So prefer [constructor injection](#constructor-injection) over field
injection.

**警告** 和方法注入一样，字段注入也是静默的，大部分情况都应该考虑避免，还是使用构造方法
注入。

Guice injects fields with the `@Inject` annotation. This is the most concise
injection, but the least testable.

Guice能够注入带有 `@Inject` 的字段，这种方法最简洁，但是也是最难以测试的。

```java
public class DatabaseTransactionLogProvider implements Provider<TransactionLog> {
  @Inject Connection connection;

  public TransactionLog get() {
    return new DatabaseTransactionLog(connection);
  }
}
```

Avoid using field injection with `final` fields, which has
[weak semantics](http://java.sun.com/javase/6/docs/api/java/lang/reflect/Field.html#set\(java.lang.Object,%20java.lang.Object\)).

避免在 `final` 里面注入，这有点弱语义问题。

## Optional Injections
## 可选注入

**TIP**: Prefer [`OptionalBinder`](Multibindings) over `@Inject(optional =
true)`.

**提示**：尽量使用`可选绑定` 而不是 `@Inject(optional = true)`。

Occasionally it's convenient to use a dependency when it exists and to fall back
to a default when it doesn't. Method and field injections may be optional, which
causes Guice to silently ignore them when the dependencies aren't available. To
use optional injection, apply the `@Inject(optional=true)` annotation:

偶尔希望对于某个依赖如果它存在则使用，如果不存在则回滚到默认的实现。因此，方法和字段注入
可能是可选的，当依赖不可用时，Guice会静默忽略掉它们。若想使用可选注入，可以加 
 `@Inject(optional=true)` 注解。

```java
public class PayPalCreditCardProcessor implements CreditCardProcessor {
  private static final String SANDBOX_API_KEY = "development-use-only";

  private String apiKey = SANDBOX_API_KEY;

  @Inject(optional=true)
  public void setApiKey(@Named("PayPal API key") String apiKey) {
    this.apiKey = apiKey;
  }
```

Mixing optional injection and just-in-time bindings may yield surprising
results. For example, the following field is always injected even when `Date` is
not explicitly bound. This is because `Date` has a public no-arguments
constructor that is eligible for just-in-time bindings.

混合可选注入以及JIT绑定可能会导致奇怪的结果，例如，下面的字段即使`Date`并没有显式绑定
也会被注入，这是因为 `Data` 有一个公共的无参构造函数，满足JIT绑定的要求。

```java
  @Inject(optional=true) Date launchDate;
```

## On-demand Injection
## 按需注入

Method and field injection can be used to initialize an existing instance. You
can use the `Injector.injectMembers` API:

方法和字段注入都可以用于初始化一个已经存在的实例，你可以使用`Injector.injectMembers`
API:

```java
  public static void main(String[] args) {
    Injector injector = Guice.createInjector(...);

    CreditCardProcessor creditCardProcessor = new PayPalCreditCardProcessor();
    injector.injectMembers(creditCardProcessor);
```

## Static Injections
## 静态注入

When
[migrating an application](http://publicobject.com/2007/07/guice-patterns-1-horrible-static-code.html)
from static factories to Guice, it is possible to change incrementally. Static
injection is a helpful crutch here. It makes it possible for objects to
_partially_ participate in dependency injection, by gaining access to injected
types without being injected themselves. Use `requestStaticInjection()` in a
module to specify classes to be injected at injector-creation time:

当从静态工厂模式迁移到Guice时，可以慢慢逐步改变代码，在该过程中，静态注入是一个挺有用
的工具，使得对象可以 _部分_ 参与到依赖注入过程中。具体来说是在没有注入它们的情况下，
能够拿到需要注入的类型。（什么意思？）在module中使用 `requestStaticInjection()`
以指定在创建注入器时需要注入的类。

```java
  @Override public void configure() {
    requestStaticInjection(ProcessorFactory.class);
    ...
  }
```

Guice will inject class's static members that have the `@Inject` annotation:

Guice将会注入类中带有`@Inject`标注的静态成员：

```java
class ProcessorFactory {
  @Inject static Provider<Processor> processorProvider;

  /**
   * @deprecated prefer to inject your processor instead.
   */
  @Deprecated
  public static Processor getInstance() {
    return processorProvider.get();
  }
}
```

Static members will not be injected at instance-injection time. This API is not
recommended for general use because it suffers many of the same problems as
static factories: it's clumsy to test, it makes dependencies opaque, and it
relies on global state.

静态成员不会在实例注入阶段注入，该API在普通场合并不推荐使用，因为它也会遇到静态工厂的
一系列问题：难于测试，依赖不透明，并且依赖于全局状态。

## Automatic Injection
## 自动注入

Guice automatically performs field and method injections on the following
type of objects:

对于以下类型，Guice能够自动使用属性或方法注入：

*   instances passed to `toInstance()` in a bind statement
*   provider instances passed to `toProvider()` in a bind statement

*   在绑定声明中传递给了`toInstance()`方法的实例
*   在绑定声明中传递给`toProvider()`方法的提供者

Those injections are performed as part of injector creation.

这些注入在注入器初始化时执行。

## Injection Points
## 注入点

<!-- TODO(xiaomingjia): Create a Guice terminology page and add link to
  injection points here.
-->

An _injection point_ is a place in the code where Guice has been asked to inject
a dependency.

一个 _注入点_ 是代码中Guice被要求注入一个依赖的一个地方。

Example injection points:

注入点举例：

*   parameters of an
    [injectable constructor](JustInTimeBindings#inject-constructors)
*   parameters of a
    [@Provides method](ProvidesMethods)
*   parameters of an [`@Inject` annotated method](#method-injection)
*   [fields annotated with `@Inject`](#field-injection)

*   一个[可注入构造器](JustInTimeBindings#inject-constructors) 的参数
*   一个[@Provides 方法](ProvidesMethods) 的参数
*   一个[被`@Inject`标记的方法](#method-injection)
*   [被 `@Inject` 标记的字段](#field-injection)