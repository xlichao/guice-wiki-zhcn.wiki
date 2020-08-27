# Guice Mental Model

_Learn about `Key`, `Provider` and how Guice is just a map_

_学习关于 `Key`, `Provider` 以及为什么Guice只是一个 映射？_

When you are reading about Guice, you often see many buzzwords ("Inversion of
control", "Hollywood principle", "injection") that make it sound confusing. But
underneath the jargon of dependency injection, the concepts aren't very
complicated. In fact, you might have written something very similar already!
This page walks through a simplified model of Guice's implementation, which
should make it easier to think about how it works.

当你看Guice相关文档时，可能会时不时看到一些流行语（“控制反转”，好莱坞原则，注入），听
起来挺奇怪的。不过在依赖注入的术语之下，这些概念并不会很复杂。实际上，你可能写过一些
比较相似的东西了！本页带你走进Guice实现的一个简化模型中，简单讨论它是怎么工作的。

**Note:** While this page doesn't assume any prior knowledge of Guice or
dependency injection, it does assume a prior working knowledge of Java,
including modern Java syntax with annotations, method references, and lambdas,
as well as knowledge of common object-oriented programming principles and
patterns.

**注意：** 虽然本页不假设你具有任何关于Guice依赖注入的先验知识，不过假定读者具有一定
的Java相关工作经验，包括带标记的现代Java语法，方法引用（Java 8），匿名函数，以及关于
一般的面向对象编程原则以及模式。

## Guice keys
## Guice的Key对象？

Guice uses [`Key`] to identify a dependency that can be resolved.

Guice 使用 [`Key`] 去声明可解析的依赖。

[`Key`]: https://google.github.io/guice/api-docs/latest/javadoc/com/google/inject/Key.html

The `Greeter` class used in the
[Getting Started Guice](GettingStarted#a-simple-guice-application) declares two
dependencies in its constructor and those dependencies are represented as `Key`
in Guice:

`Greeter` 类的构造方法使用在
[开始使用](GettingStarted#a-simple-guice-application)中描述过的两个依赖，这些依赖在
Guice中以`key`表示。

*   `@Message String` --> `Key<String>`
*   `@Count int` --> `Key<Integer>`

The simplest form of a `Key` represents a type in Java:

`Key`最简单的形式表示Java中的一个类型

```java
// Identifies a dependency that is an instance of String.
// 确定一个依赖是String的一个实例
Key<String> databaseKey = Key.get(String.class);
```

However, applications often have dependencies that are of the same type:

但是，应用很多时候有不少相同类型的依赖:

```java
final class MultilingualGreeter {
  private String englishGreeting;
  private String spanishGreeting;

  MultilingualGreeter(String englishGreeting, String spanishGreeting) {
    this.englishGreeting = englishGreeting;
    this.spanishGreeting = spanishGreeting;
  }
}
```

Guice uses [binding annotations](BindingAnnotations) to distinguish dependencies
that are of the same type, that is to make the type more specific:

Guice 使用 [绑定注解](BindingAnnotations) 来分辨相同类型的依赖，使类型更加具体：

```java
final class MultilingualGreeter {
  private String englishGreeting;
  private String spanishGreeting;

  @Inject
  MultilingualGreeter(
      @English String englishGreeting, @Spanish String spanishGreeting) {
    this.englishGreeting = englishGreeting;
    this.spanishGreeting = spanishGreeting;
  }
}
```

`Key` with binding annotations can be created as:

带有绑定注解的`Key`可以这样创建：（哪里来的English.class？）

```java
Key<String> englishGreetingKey = Key.get(String.class, English.class);
Key<String> spannishGreetingKey = Key.get(String.class, Spanish.class);
```

When an application calls `injector.getInstance(MultilingualGreeter.class)` to
create an instance of `MultilingualGreeter`. This is the equivalent of doing:

当一个应用调用`injector.getInstance(MultilingualGreeter.class)`来创建
`MultilingualGreeter`的一个实例时，等效于以下代码：

```java
// Guice internally does this for you so you don't have to wire up those
// dependencies manually.
// Guice在内部执行了这一切，所以你不需要手动将依赖连起来。
String english = injector.getInstance(Key.get(String.class, English.class));
String spanish = injector.getInstance(Key.get(String.class, Spanish.class));
MultilingualGreeter greeter = new MultilingualGreeter(english, spanish);
```

To summarize: **Guice `Key` is a type combined with an optional binding
annotation used to identify dependencies.**

总而言之：**Guice 的`Key`是一个结合了可选绑定注解去区分依赖的类型。 **

## Guice `Provider`
## Guice的提供者`Provider`

Guice uses
[`Provider`](https://google.github.io/guice/api-docs/latest/javadoc/com/google/inject/Provider.html)
to represent factories that are capable of creating objects to satisfy
dependency requirements.

Guice使用[`Provider`](https://google.github.io/guice/api-docs/latest/javadoc/com/google/inject/Provider.html) 表示能够创建对象以满足依赖的工厂。

`Provider` is an interface with a single method:

`Provider` 是一个仅有一个方法的接口:
```java
interface Provider<T> {
  /** Provides an instance of T.**/
  /** 提供类型 T 的实例**/
  T get();
}
```

Each class that implements `Provider` is a bit of code that knows how to give
you an instance of `T`. It could call `new T()`, it could construct `T` in some
other way, or it could return you a precomputed instance from a cache.

每一个实现了`Provider`接口的类都是一些知道如何为你创建一个`T`实例的代码，无论是直接调用
`new T()`还是别的方法，甚至是直接从缓存里面给你拿出一个预先创建好的对象。

Most applications do not implement `Provider` interface directly, they use
`Module` to configure Guice injector and Guice injector internally creates
`Provider`s for all the object it knows how to create.

大多数应用都不会直接实现 `Provider` 接口，它们使用 `Module` 来设置Guice的注入器，由
注入器内部为已知创建方法的类型构建`Provider`的实例。

For example, the following Guice module creates two `Provider`s:

例如，下面的Guice模块会构建两个`Provider`：

```java
class DemoModule extends AbstractModule {
  @Provides
  @Count
  static Integer provideCount() {
    return 3;
  }

  @Provides
  @Message
  static String provideMessage() {
    return "hello world";
  }
}
```

*   `Provider<String>` that returns the message "hello world"
*   `Provider<Integer>` that calls the `provideCount` method and returns `3`
*   `Provider<String>` 返回欢迎字符串 "hello world"
*   `Provider<Integer>` 调用 `provideCount` 方法并返回 `3`

## Guice mental model
## Guice 的虚拟建模

A good way to think about Guice is to **imagine it as a big map of `Map<Key<?>,
Provider<?>>`** (Of course, that's not type safe because the two wildcard
generics won't match. This is a simplified mental model, not a rigorous
implementation.)

可以将Guice考虑为**一个巨大的映射 `Map<Key<?>,Provider<?>>`**（虽然这明显不是类型
安全的，因为这两个通配符表示的类型可能并不匹配，这只是一个简单的虚拟模型，并不是严格
实现。）

Like `Provider`s, most applications do not create `Key` directly but rather use
`Module`s to configure the mapping from `Key` to `Provider`.

就像`Provider`一样，大多数应用不会直接创建`Key`，而是使用`Module`去构建`Key`和
`Provider`之间的映射。

### Modules add things into the map
## `Module`构造了映射

Modules exist as bundles of configuration logic that just add things into the
Guice map. There are two ways to do this: either using method annotations like
`@Provides`, or by using the Guice Domain Specific Language (DSL).

Module就是将东西添加到Guice的映射中的捆绑设置过程。里面有两种方法可以绑定：一种是
使用方法注解，例如`@Provides`，或者是使用Guice的领域特定语言。

Conceptually, these APIs simply provide ways to manipulate the Guice map. The
manipulations they do are pretty straightforward. Here are some example
translations, shown using Java 8 syntax for brevity and clarity:

从概念上来说，这些API只是提供了操作Guice映射的方法，它们所做的操作其实非常简单直接，
以下是一些对照例子，为了简洁明了使用了Java 8 的语法。

<!-- mdformat off(Multiline table is not supported in Github) -->
| Guice DSL syntax                   | Mental model                                                                       |
| ---------------------------------- | ---------------------------------------------------------------------------------- |
| `bind(key).toInstance(value)`      | `map.put(key, () -> value)`  <br>(instance binding)                                |
| `bind(key).toProvider(provider)`   | `map.put(key, provider)` <br>(provider  binding)                                   |
| `bind(key).to(anotherKey)`         | `map.put(key, map.get(anotherKey))` <br>(linked binding)                           |
| `@Provides Foo provideFoo() {...}` | `map.put(Key.get(Foo.class), module::provideFoo)` <br> (provider method binding) |
<!-- mdformat on -->

`DemoModule` adds two entries into the Guice map:

`DemoModule`给Guice的映射添加了两个入口:

*   `@Message String` --> `() -> "hello world"`
*   `@Count Integer` --> `() -> DemoModule.provideCount()`

### You don't *pull* things out of a map, you *declare* that you need them
### 你需要的对象其实不是从映射中拿出来，而是通过声明获得

This is the essence of dependency injection. If you need something, you don't go
out and get it from somewhere, or even ask a class to return you something.
Instead, you simply declare that you can't do your work without it, and rely on
someone else to give you what you need.

这是依赖注入的本质，如果你需要啥东西，你并不是自己去找它，或者要某个类给你返回它，
而是，你可以简单地直接说你需要它来完成你的工作，然后就有人过来把你要的都给你。

This model is backwards from how most people think about code: it's a more
*declarative* model rather than an *imperative* one. This is why dependency
injection is often described as a kind of *inversion of control* (IoC).

这个模型可能和大多数人想的不太一样，这更多的是一个*声明式*模型，而不是*实现式*。
这就是依赖注入经常被说是一种*控制反转*的原因。

Some ways of declaring that you need something:

你可以通过一些方法声明你需要啥：

1.  An argument to an `@Inject` constructor: 被`@Inject`注解的构造方法的参数：

    ```java
    class Foo {
      private Database database;

      @Inject
      Foo(Database database) {  // We need a database, from somewhere
        this.database = database;
      }
    }
    ```

1.  An argument to a `@Provides` method: 被`@Provides`注解的方法的参数：

    ```java
    @Provides
    Database provideDatabase(
        // We need the @DatabasePath String before we can construct a Database
        @DatabasePath String databasePath) {
      return new Database(databasePath);
    }
    ```

This example is intentionally the same as the example `Foo` class from
[Getting Started Guide](GettingStarted#what-is-dependency-injection), adding
only the `@Inject` annotation on the constructor, which marks the constructor as
being available for Guice to use.

这个例子故意和 [开始使用](GettingStarted#what-is-dependency-injection) 的类`Foo`
设置得一样，只在构造方法上添加了`@Inject`的注解，告诉Guice要使用构造函数。

### Dependencies form a graph
### 从图中获取依赖

When injecting a thing that has dependencies, Guice recursively injects the
dependencies. You can imagine that in order to inject an instance of `Foo` as
shown above, Guice creates `Provider` implementations that look like these:

当注入具有依赖关系的事物时，Guice递归注入依赖关系。 可以想象一下，为了注入一个如上所示
的`Foo`实例，Guice创建了如下所示的`Provider`实现：

```java
class FooProvider implements Provider<Foo> {
  @Override
  public Foo get() {
    Provider<Database> databaseProvider = guiceMap.get(Key.get(Database.class));
    Database database = databaseProvider.get();
    return new Foo(database);
  }
}

class ProvideDatabaseProvider implements Provider<Database> {
  @Override
  public Database get() {
    Provider<String> databasePathProvider =
        guiceMap.get(Key.get(String.class, DatabasePath.class));
    String databasePath = databasePathProvider.get();
    return module.provideDatabase(databasePath);
  }
}

```

Dependencies form a *directed graph*, and injection works by doing a depth-first
traversal of the graph from the object you want up through all its dependencies.

依赖关系形成一个*有向图*，注入通过对想要的对象的所有依赖关系进行深度优先遍历来进行注入。

A Guice `Injector` object represents the entire dependency graph. To create an
`Injector`, Guice needs to validate that the entire graph works. There can't be
any "dangling" nodes where a dependency is needed but not provided.[^3] If the
graph is invalid for any reason, Guice throws a `CreationException` that
describes what went wrong.

Guice Injector对象代表整个依赖图。 要创建一个“注入器”，Guice需要验证整个图形是否有效。
不可能有任何需要依赖但没有提供依赖的“悬空”节点。[^ 3]如果图形由于某种原因而无效，Guice
会抛出一个“ CreationException”来描述出了什么问题。

Usually, a `CreationException` just means that you're trying to use something
(like a `Database`), but you forgot to include the module that provides it.
Other times, it can mean that you mistyped something.

通常，`CreationException`只是意味着您尝试使用某种东西（例如`Database`），但是您忘记了
包括提供它的模块。 其他时候，这可能意味着您输入了错误的内容。

[^3]: The reverse case is not an error: it's fine to provide something even if
    nothing ever uses it—it's just dead code in that case. That said, just
    like any dead code, it's best to delete providers if nobody uses them
    anymore.

## What's next?
## 下一个

Learn how to use [`Scopes`](Scopes) to manage the lifecycle of objects created
by Guice and the many different ways to
[add entries into the Guice map](Bindings).

学习如何使用[`作用域`](Scopes) 来管理对象的生命周期，而且这可能有多种方法去添加
[Guice 的映射](Bindings).