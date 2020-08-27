# Binding Annotations
# 绑定注解

Occasionally you'll want multiple bindings for the same type. For example, you
might want both a PayPal credit card processor and a Google Checkout processor.
To enable this, bindings support an optional *binding annotation*. The
annotation and type together uniquely identify a binding. This pair is called a
*key*.

偶尔你可能会想对一个类型绑定多次，例如，你可能会用到Paypal信用卡以及一个Google钱包，
因此，绑定支持一个可选的*绑定注解*，注解和类型一起表示了一个唯一的绑定，这一对元素一起
称为一个*key*。

## Defining binding annotations
## 定义绑定注解

Binding annotations are Java annotations that are annotated with meta annotation
`@Qualifier` or `@BindingAnnotation`.

绑定注解是用元注解`@Qualifier` 或者 `@BindingAnnotation` 注解过的Java注解。

Defining a binding annotation requires two lines of code plus several imports.
Put this in its own `.java` file or inside the type that it annotates.

定义一个绑定注解需要两行代码和一些import：

```java
package example.pizza;

import static java.lang.annotation.ElementType.PARAMETER;
import static java.lang.annotation.ElementType.FIELD;
import static java.lang.annotation.ElementType.METHOD;
import static java.lang.annotation.RetentionPolicy.RUNTIME;

import java.lang.annotation.Target;
import java.lang.annotation.Retention;
import javax.inject.Qualifier;

@Qualifier
@Target({ FIELD, PARAMETER, METHOD })
@Retention(RUNTIME)
public @interface PayPal {}

// Older code may still use Guice `BindingAnnotation` in place of the standard
// `@Qualifier` annotation. New code should use `@Qualifier` instead.
// 老代码可能会仍然使用 Guice 的`BindingAnnotation`而不是标准的 `@Qualifier` 
// 新代码应该使用 `@Qualifier` 。
@BindingAnnotation
@Target({ FIELD, PARAMETER, METHOD })
@Retention(RUNTIME)
public @interface GoogleCheckout {}
```

You don't need to understand all of these meta-annotations, but if you're
curious:

你如果好奇一下想了解一下这些元注解的话：

*   `@Qualifier` is a [JSR-330](JSR330) meta-annotation that tells Guice that
    this is a binding annotation. Guice will produce an error if multiple
    binding annotations are ever applied to the same member. Guice's
    `@BindingAnnotation` is also used for this purpose in older code.

*   `@Qualifier` 是在 [JSR-330](JSR330) 中定义的元注解，用于告诉Guice这是一个绑定
    注解，Guice会在多个绑定注解应用到同一个成员时报错。Guice老代码中用的
    `@BindingAnnotation`用途与之相似
    
*   `@Target({FIELD, PARAMETER, METHOD})` is a courtesy to your users. It
    prevents `@PayPal` from accidentally being applied where it serves no
    purpose.

*   `@Target({FIELD, PARAMETER, METHOD})` 是对用户友好的注解，它防止`@PayPal`
    被偶然用于不应该用的地方。（为什么是对用户友好的注解？？）
    
*   `@Retention(RUNTIME)` makes the annotation available at runtime, which is
    required in Guice.

*   `@Retention(RUNTIME)` 使注解在运行时可用，满足Guice的要求。

To depend on the annotated binding, apply the annotation to the injected
parameter:

可以将绑定注解放在需要注入的参数上：

```java
public class RealBillingService implements BillingService {

  @Inject
  public RealBillingService(@PayPal CreditCardProcessor processor,
      TransactionLog transactionLog) {
    ...
  }
```

Lastly we create a binding that uses the annotation:

最后我们创建一个使用该注解的绑定：（具体什么含义？）

```java
final class CreditCardProcessorModule extends AbstractModule {
  @Override
  protected void configure() {
    // This uses the optional `annotatedWith` clause in the `bind()` statement
    // 在bind()中使用了可选的`annotatedWith`子句
    bind(CreditCardProcessor.class)
        .annotatedWith(PayPal.class)
        .to(PayPalCreditCardProcessor.class);
  }

  // This uses binding annotation with a @Provides method
  // 这将@Provides方法和绑定注解结合起来用
  // 哪里来的 @Checkout？
  @Provides
  @Checkout
  CreditCardProcessor provideCheckoutProcessor(
      CheckoutCreditCardProcessor processor) {
    return processor;
  }
}
```

## @Named

Guice comes with a built-in binding annotation `@Named` that takes a string:

Guice有一个内置的绑定注解`@Named`，接受一个字符串：

```java
public class RealBillingService implements BillingService {

  @Inject
  public RealBillingService(@Named("Checkout") CreditCardProcessor processor,
      TransactionLog transactionLog) {
    ...
  }
```

To bind a specific name, use `Names.named()` to create an instance to pass to
`annotatedWith`:

为了绑定一个确定的名字，使用 `Names.named()`以创建一个传递给`annotatedWith`的实例。
// 哪里有`annotatedWith`？

```java
final class CreditCardProcessorModule extends AbstractModule {
  @Provides
  @Named("Checkout")
  CreditCardProcessor provideCheckoutProcessor(
      CheckoutCreditCardProcessor processor) {
    return processor;
  }
}
```

Since the compiler can't check the string, we recommend using `@Named`
sparingly. Defining your own purpose-built annotations provides better
type-safety.

因为编译器是不会检查字符串的，我们建议谨慎使用`@Named`注解，定义你自己的专用注解
可以提高类型安全性。

## Binding Annotations with Attributes
## 带有属性的绑定注解

Guice supports binding annotations that have attribute values (like `@Named`).
In the rare case that you need such an annotation (and can't use an `@Provides`
method) we encourage you to use
[`@AutoAnnotation`](https://github.com/google/auto/blob/master/value/userguide/howto.md#annotation)
from the Auto/Value project, as properly implementing an annotation is
error-prone. If you do decide to manually create a custom implementation be sure
to properly implement the `equals()` and `hashCode()` specifications detailed in
the
[`Annotation` Javadoc](https://docs.oracle.com/javase/8/docs/api/java/lang/annotation/Annotation.html).
Pass an instance of this class to the `annotatedWith()` binding clause.

Guice支持具有属性值的绑定注解（例如@Named）。但是仅在极少数的情况下你才需要这样的注解
（还不能使用 `@Provides`方法）。在Auto/Value项目中，因为手动实现一个正确的注解容易出错，
我们鼓励你使用`@AutoAnnotation`。如果你决定手动创建一个自定义的实现，请确保正确实现了
`Annotation` Javadoc中详细说明了的`equals()` 和 `hashCode()` 方法。
最后将该类的实例传递给`annotatedWith()`以绑定。