# Just-in-time Bindings
# 即时绑定

_Bindings that are created automatically by Guice_

_由Guice自动创建的绑定_

When the injector needs an instance of a type, it needs a binding. The bindings
in a modules are called *explicit bindings*, and the injector uses them whenever
they're available. If a type is needed but there isn't an explicit binding, the
injector will attempt to create a *Just-In-Time binding*. These are also known
as *JIT bindings* or *implicit bindings*.

注入器需要一个绑定来拿到某个类型的一个实例，在Guice的模块中绑定称为*显式绑定*，注入器
在任何时候都可以使用这些绑定。如果一个类型没有显式的绑定，注入器会尝试创建一个
*即时绑定*，这也叫*JIT绑定*或者*隐式绑定*。

## @Inject Constructors
## @Inject 构造方法

Guice can create bindings for concrete types by using the type's *injectable
constructor*. Guice considers a constructor injectable if:

Guice可以给实体类使用该类型的*可注入构造函数*创建绑定。判断一个构造函数是否可注入的
标准是：

*   (**recommended**) The constructor is explicitly annotated with `@Inject`
    (both `com.google.inject.Inject` and `javax.inject.Inject` are supported).
*   (**推荐的**) 这个构造函数被 `@Inject` 注解了
    (`com.google.inject.Inject` 和  `javax.inject.Inject` 都可以).
*   or, the constructor takes zero arguments, **and**
    *   the constructor is non-private and defined in a non-private class (Guice
        supports private constructor only when it is defined in a private class,
        however, private constructors are not recommended because they can be
        slow in Guice due to the cost of reflection).
    *   the injector has not opted in to require explicit @Inject constructor,
        see
        [explicit @Inject constructors](#explicit-inject-constructors-feature)
        section below.

*   或者, 该构造方法没有要求输入参数, **并且**
    *   该构造方法不是私有的，并且在一个不是私有的类中定义(Guice仅支持定义在私有类中
    的私有构造方法，然而，私有构造方法并不推荐，因为它们被Guice调用的时候会依赖反射，
    这会拖慢一点速度)。
    *   注入器尚未选中要求显式@Inject构造方法，详见
        [显式 @Inject 构造方法](#explicit-inject-constructors-feature)

**Injectable constructor examples:**

**可注入的构造函数例子:**

```java {.good}
public final class Foo {
  // An @Inject annotated constructor.
  // 被 @Inject 注解.
  @Inject
  Foo(Bar bar) {
    ...
  }
}

public final class Bar {
  // A no-arg non private constructor.
  // 没有参数也不是私有.
  Bar() {}

  private static class Baz {
    // A private constructor to a private class is also usable by Guice, but
    // this is not recommended since it can be slow.
    // 私有类的私有构造函数也行（是不是还得静态？）
    // 不过因为有点慢而不推荐
    private Baz() {}
  }
}
```

A constructor is **not injectable** if:

*   The constructor takes one or more arguments and is not annotated with
    `@Inject`.
*   There are more than one `@Inject` annotated constructors.
*   The constructor is defined in a non-static nested class. Inner classes have
    an implicit reference to their enclosing class that cannot be injected.

一个构造方法是 **不可注入的** 如果:

**不可注入的构造方法的例子:**

```java {.bad}
public final class Foo {
  // Not injectable because the construct takes an argument and there is no
  // @Inject annotation.
  // 没有@Inject的情况下又有输入参数
  Foo(Bar bar) {
    ...
  }
}

public final class Bar {
  // Not injectable because the constructor is private
  // 私有的构造方法
  private Bar() {}

  class Baz {
    // Not injectable because Baz is not a static inner class
    // 这个类不是静态的
    Baz() {}
  }
}
```

#### Explicit @Inject constructors feature
#### 显式 @Inject 注解构造函数

An application can opt-in to enforce that Guice only use `@Inject` annotated
constructors by calling `binder().requireAtInjectRequired()` in a module that is
installed in the injector. When opted-in, Guice will only consider `@Inject`
annotated constructors and if there is none then a `MISSING_CONSTRUCTOR` is
reported.

应用可以通过在传递给注入器的Guice模块中调用`binder().requireAtInjectRequired()`
强制Guice仅调用被`@Inject`注解的构造方法。如果找不到的话，Guice会报
`MISSING_CONSTRUCTOR`。

**TIP:** Install `Modules.requireAtInjectOnConstructorsModule()` to opt-in for
`@Inject` on constructor requirement.

**提示**：也可以在构造方法依赖加入`Modules.requireAtInjectOnConstructorsModule()`

## @ImplementedBy

Annotate types tell the injector what their default implementation type is. The
`@ImplementedBy` annotation acts like a [linked binding](LinkedBindings),
specifying the subtype to use when building a type.

该注解告诉注入器这个类型的默认实现类，表现有点像[关联绑定](LinkedBindings)，
在构建一个类型时候能够指定一个具体使用的子类型。

```java
@ImplementedBy(PayPalCreditCardProcessor.class)
public interface CreditCardProcessor {
  ChargeResult charge(String amount, CreditCard creditCard)
      throws UnreachableException;
}
```

The above annotation is equivalent to the following `bind()` statement:

上面的注解等效于下面的`bind()`声明：

```java
    bind(CreditCardProcessor.class).to(PayPalCreditCardProcessor.class);
```

If a type is in both a `bind()` statement (as the first argument) and has the
`@ImplementedBy` annotation, the `bind()` statement is used. The annotation
suggests a _default implementation_ that can be overridden with a binding. Use
`@ImplementedBy` carefully; it adds a compile-time dependency from the interface
to its implementation.

如果一个类型同时存在`bind()`（作为第一个参数）和`@ImplementedBy`注解，那么Guice会使用
`bind()`指定的实现。这意味着实际上这个 _默认实现_ 是可以被绑定覆盖掉的。小心使用这个
注解，因为它在编译期就给接口和实现之间引入了依赖。

## @ProvidedBy

`@ProvidedBy` tells the injector about a `Provider` class that produces
instances:

`@ProvidedBy` 给注入器指定了能产生这个类型实例的注入器`Provider`类。

```java
@ProvidedBy(DatabaseTransactionLogProvider.class)
public interface TransactionLog {
  void logConnectException(UnreachableException e);
  void logChargeResult(ChargeResult result);
}
```

The annotation is equivalent to a `toProvider()` binding:

这个注解和`toProvider()`绑定是等效的。

```java
    bind(TransactionLog.class)
        .toProvider(DatabaseTransactionLogProvider.class);
```

Like `@ImplementedBy`, if the type is annotated and used in a `bind()`
statement, the `bind()` statement will be used.

和 `@ImplementedBy` 相似，如果这个类型在 `bind()` 绑定了，那么 `bind()`的绑定
会被优先使用。

## Enforce Explicit Bindings
## 强制显式绑定

_New in Guice 3.0_

To disable implicit bindings, you can use the `requireExplicitBindings` API:

如果想关掉隐式绑定，你可以使用 `requireExplicitBindings`：

```java
final class ExplicitBindingModule extends AbstractModule {
  @Override
  protected void configure() {
    binder().requireExplicitBindings();
  }
}
```

Installing the above module will cause Guice to enforce that all bindings must
be listed in a Module in order to be injected.

导入这个模块会导致Guice强制所有的绑定都必须在模块里面列出才允许注入。