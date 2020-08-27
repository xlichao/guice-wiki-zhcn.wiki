# Scopes
# 作用域

By default, Guice returns a new instance each time it supplies a value. This
behaviour is configurable via *scopes*. Scopes allow you to reuse instances: for
the lifetime of an application, a session, or a request.

默认来说，Guice每次都会返回一个新的实例，这个行为可以通过*作用域*设置，它允许你重复利用
实例，并具有多个生命周期级别：应用级、会话、或者请求。

## Built-in scopes
## 内置作用域

### Singleton
### 单例

Guice comes with a built-in `@Singleton` scope that reuses the same instance
during the lifetime of an application within a single injector. Both
`javax.inject.Singleton` and `com.google.inject.Singleton` are supported by
Guice, but prefer the standard `javax.inject.Singleton` since it is also
supported by other injection frameworks like Dagger.

Guice会将被`@Singleton`注解的实例在单一注入器中以及整个应用的生命周期之间重复使用。
`javax.inject.Singleton` 和 `com.google.inject.Singleton` 都可以被Guice识别，不
过使用标准的`javax.inject.Singleton`注解会更好，因为能够和其他注入框架兼容。

### RequestScoped
### 请求作用域

The [servlet extension](Servlet) includes
additional scopes for web apps such as `@RequestScoped`.

[微服务扩展](Servlet) 包含了针对web应用的额外作用域，如`@RequestScoped`。

## Applying Scopes
## 应用作用域

Guice uses annotations to identify scopes. Specify the scope for a type by
applying the scope annotation to the implementation class. As well as being
functional, this annotation also serves as documentation. For example,
`@Singleton` indicates that the class is intended to be threadsafe.

Guice使用在实现类上的注解区分作用域，同时，注解也相当于一个文档，例如`@Singleton`
相当于表明这个类是线程安全的。

```java
@Singleton
public class InMemoryTransactionLog implements TransactionLog {
  /* everything here should be threadsafe! */
}
```

Scopes can also be configured in `bind` statements:

也可以在`bind`声明中指定作用域：

```java
  bind(TransactionLog.class).to(InMemoryTransactionLog.class).in(Singleton.class);
```

And by annotating `@Provides` methods:

或者在声明提供者`@Provides`同时注明：

```java
  @Provides @Singleton
  TransactionLog provideTransactionLog() {
    ...
  }
```

If there's conflicting scopes on a type and in a `bind()` statement, the
`bind()` statement's scope will be used. If a type is annotated with a scope
that you don't want, bind it to `Scopes.NO_SCOPE`.

如果`bind()` 和声明中注解的作用域有冲突，以`bind()` 为准，如果注解的作用域是你不想要的
可以绑定到`Scopes.NO_SCOPE`。

In linked bindings, scopes apply to the binding source, not the binding target.
Suppose we have a class `Applebees` that implements both `Bar` and `Grill`
interfaces. These bindings allow for *two* instances of that type, one for
`Bar`s and another for `Grill`s:

在关联绑定中，作用域仅应用于绑定的源，而不是绑定的目标，如将接口`Bar` 和 `Grill`与它们
的实现`Applebees`绑定时声明单例，则仅允许两个`Applebees`对象存在，一个是`Bar`的实现，
另一个则是`Grill`的实现。

```java
  bind(Bar.class).to(Applebees.class).in(Singleton.class);
  bind(Grill.class).to(Applebees.class).in(Singleton.class);
```

This is because the scopes apply to the bound type (`Bar`, `Grill`), not the
type that satisfies that binding (`Applebees`). To allow only a single instance
to be created, use a `@Singleton` annotation on the declaration for that class.
Or add another binding:

这是因为作用域仅用于绑定的类型(`Bar`, `Grill`)而不是满足这些绑定的类型(`Applebees`)，
如果希望仅创建`Applebees`的一个实例，需要将 `@Singleton`注解用于该类的声明，或者添加
一个新的绑定：

```java
  bind(Applebees.class).in(Singleton.class);
```

This binding makes the other two `.in(Singleton.class)` clauses above
unnecessary.

使用该绑定后，上面的两次`.in(Singleton.class)`子句是不必要的了。

The `in()` clause accepts either a scoping annotation like `RequestScoped.class`
and also `Scope` instances like `ServletScopes.REQUEST`:

`in()` 子句也接受作用域的注解如`RequestScoped.class` 或者作用域的实例如
`ServletScopes.REQUEST`

```java
  bind(UserPreferences.class)
      .toProvider(UserPreferencesProvider.class)
      .in(ServletScopes.REQUEST);
```

The annotation is preferred because it allows the module to be reused in
different types of applications. For example, an `@RequestScoped` object could
be scoped to the HTTP request in a web app and to the RPC when it's in an API
server.

使用注解形式会好一些，因为这样就允许绑定模块被别的不同类型应用重用。如`@RequestScoped`
限制的作用域在web应用中可以代表一个HTTP请求，而在API服务器中可能代表了一次RPC调用。

## Eager Singletons
## 即时单例

Guice has special syntax to define singletons that can be constructed eagerly:

Guice有一个特别的语法，可以标注能够马上构造的单例：

```java
  bind(TransactionLog.class).to(InMemoryTransactionLog.class).asEagerSingleton();
```

Eager singletons reveal initialization problems sooner, and ensure end-users get
a consistent, snappy experience. Lazy singletons enable a faster
edit-compile-run development cycle. Use the `Stage` enum to specify which
strategy should be used.

即时单例能够马上发现初始化的问题，并且保证最终用户能够获得一个一致而快速的体验，而延迟加载
的单例可以提高编辑-编译-运行的开发循环速度，使用`Stage`枚举可以指定具体使用哪种策略：

<!-- mdformat off(Multiline table is not supported in Github) -->
|                      | PRODUCTION | DEVELOPMENT|
|--------------------- | ---------- | -----------|
|.asEagerSingleton()   | eager      | eager      |
|.in(Singleton.class)  | eager      | lazy       |
|.in(Scopes.SINGLETON) | eager      | lazy       |
|@Singleton            | eager\*    | lazy       |
<!-- mdformat on -->

\* Guice will only eagerly build singletons for the types it knows about. These
are the types mentioned in your modules, plus the transitive dependencies of
those types.

\* Guice只会针对已知类型即时构建单例。这些已知类型包括你在绑定模块中提到的类型，以及
这些类型的可传递的依赖。

## Choosing a scope
## 选择作用域

If the object is *stateful*, the scoping should be obvious. Per-application is
`@Singleton`, per-request is `@RequestScoped`, etc. If the object is *stateless*
and *inexpensive to create*, scoping is unnecessary. Leave the binding unscoped
and Guice will create new instances as they're required.

如果对象是*有状态*的，那么作用域会比较明显。生命周期在于每个应用周期的话则是`@Singleton`
，每个请求则是`@RequestScoped`，以此类推。如果这个对象是*无状态*的，以及*创建代价高*的，
限定作用域并不必要。绑定的时候不指定作用域，那么Guice会在每次请求的时候创建一个新的对象。

Singletons are popular in Java applications but they don't provide much value,
especially when dependency injection is involved. Although singletons save
object creation (and later garbage collection), initialization of the singleton
requires synchronization; getting a handle to the single initialized instance
only requires reading a volatile. Singletons are most useful for:

单例模式在Java应用中是比较普遍的，因为它们不会引入较大的改动，尤其是在使用依赖注入的时候
。虽然单例模式节约了对象创建以及垃圾回收的开销，但是它的初始化要求是同步的，获取其初始化
后的单一对象的引用仅需要读取一个变量。因此，单例模式一般用于：

*   stateful objects, such as configuration or counters
*   objects that are expensive to construct or lookup
*   objects that tie up resources, such as a database connection pool.

*   静态对象，例如配置类或者计数器
*   难以构建或查找的对象
*   与资源绑定的对象，例如数据库连接池

## Scopes and Concurrency
## 作用域和并发

Classes annotated `@Singleton` and `@SessionScoped` *must be threadsafe*.
Everything that's injected into these classes must also be threadsafe.
[Minimize mutability](MinimizeMutability) to limit the amount of state that
requires concurrency protection.

被标注成 `@Singleton` 以及  `@SessionScoped` 的类必须是*线程安全*的。任何注入这些
的类也必须是线程安全的。

`@RequestScoped` objects do not need to be threadsafe. It is usually an error
for a `@Singleton` or `@SessionScoped` object to depend on an `@RequestScoped`
one. Should you require an object in a narrower scope, inject a `Provider` of
that object.

`@RequestScoped` 的对象则不需要是线程安全的，如果出现了 `@Singleton` 或者
`@SessionScoped` 对象依赖于`@RequestScoped` 的对象，一般都是错误的。假如你想要拿到
一个更窄作用域的对象，则注入该对象的`Provider`。

## Using `NO_SCOPE` in tests
## 在测试中使用 `NO_SCOPE`

If you are testing a Guice module that uses scopes (especially
[custom scopes](CustomScopes)) but don't
actually care about the scoping of the binding in the tests, you can use Guice's
`Scopes.NO_SCOPE` to override a specific scope. `NO_SCOPE` is an implementation
of `Scope` that returns a new instance every time an object is requested.

如果你想测试一个标注了作用域，尤其是[自定义作用域](CustomScopes)的Guice模块，但在
测试中其实并不在意作用域，你可以使用`Scopes.NO_SCOPE` 覆盖掉一个特定的作用域。
`NO_SCOPE` 是`Scope`的一个实现，在每次需要某个对象时都会返回一个新的实例。

Example test that binds `BatchScoped` to `NO_SCOPE`:

一个将自定义的 `BatchScoped` 作用域绑定到`NO_SCOPE`的例子：

```java
import com.google.inject.Scopes;

@RunWith(Junit4.class)
final class FooTest {
  static class TestModule extends AbstractModule {
    @Override
    protected void configure() {
      bind(BatchScoped.class).to(Scopes.NO_SCOPE);
    }
  }
}
```

`BatchScoped` in the above example is a custom
[scope annotation](CustomScopes#defining-a-scoping-annotation).

上面的例子中`BatchScoped`是一个自定义的
[作用域注解](CustomScopes#defining-a-scoping-annotation).