# Built-in Bindings
# 内置绑定

_More bindings that you can use_

_便于使用的更多绑定_

**NOTE**: It's very rare that you'd need to use those built-in bindings.

**注意**：其实你很少会用到这些内置绑定。

Alongside explicit and [just-in-time bindings](JustInTimeBindings) additional
bindings are automatically included in the injector. Only the injector can
create these bindings and attempting to bind them yourself is an error.

除了显式和[JIT绑定](JustInTimeBindings)之外，有一些绑定也是注入器自动包含了的。这些绑定
仅能被注入器自动处理，如果你试图手动去绑定的话那可就大错特错。

## Loggers

Guice has a built-in binding for `java.util.logging.Logger`, intended to save
some boilerplate. The binding automatically sets the logger's name to the name
of the class into which the Logger is being injected..

Guice针对 `java.util.logging.Logger`实现了内置绑定，能够节约一些八股代码。这个绑定
在注入的时候将自动将logger的名字设置成类的名字。

```java
@Singleton
public class ConsoleTransactionLog implements TransactionLog {

  private final Logger logger;

  @Inject
  public ConsoleTransactionLog(Logger logger) {
    this.logger = logger;
  }

  public void logConnectException(UnreachableException e) {
    /* the message is logged to the "ConsoleTransacitonLog" logger */
    logger.warning("Connect exception failed, " + e.getMessage());
  }
```

## The Injector
## 注入器

In framework code, sometimes you don't know the type you need until runtime. In
this rare case you should inject the injector. Code that injects the injector
does not self-document its dependencies, so this approach should be done
sparingly.

在框架代码中，有时候你不到运行的时候都不知道需要什么类型。在这种罕见的情况你可以注入一个
注入器。但是注入注入器的这种行为并不会清晰地在代码中表示出它的依赖，因此这种方法应该尽可能
少用。

## Providers

For every type Guice knows about, it can also inject a Provider of that type.
[Injecting Providers](InjectingProviders) describes this in detail.

对于任何Guice了解的类型，注入该类型的提供者也似乎可以的。
[注入提供者](InjectingProviders) 详细说明了这一切。

## TypeLiterals

Guice has complete type information for everything it injects. If you're
injecting parameterized types, you can inject a `TypeLiteral<T>` to reflectively
tell you the element type.

Guice知道它注入的任意对象的完整类型信息，如果你想注入一个参数类型的话，你可以注入一个
`TypeLiteral<T>`以利用反射告诉你这个元素的类型。

## The Stage
## 阶段

Guice supports a stage enum to differentiate between development and production
runs.

Guice支持用阶段枚举来区分开发和生产阶段。

## MembersInjectors

When binding to providers or writing extensions, you may want Guice to inject
dependencies into an object that you construct yourself. To do this, add a
dependency on a `MembersInjector<T>` (where T is your object's type), and then
call `membersInjector.injectMembers(myNewObject)`. When `injectMembers` is
called, Guice will perform [field and method injection](Injections) on
`myNewObject`.

当绑定到提供者或者某些扩展时，你可能希望Guice将依赖注入到你自己构建的对象中。为此，
添加一个对 `MembersInjector<T>` (其中T是你的对象类型)的依赖，然后调用
`membersInjector.injectMembers(myNewObject)`。当 `injectMembers` 被调用的时候
Guice会对`myNewObject`执行[字段和方法注入](Injections)