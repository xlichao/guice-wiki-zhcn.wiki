_How to start doing dependency injection with Guice._

_如何使用Guice开始依赖注入_

## Getting Started
## 开始使用

Guice is a framework that makes it easier for your application to use the
dependency injection (DI) pattern. This getting started guide will walk you
through a simple example of how you can use Guice to incorporate dependency
injection into your application.

Guice是一个依赖注入框架，能够让你的应用简单地引入依赖注入模式。本向导会带领你通过一个
简单地例子说明如何使用Guice。

### What is dependency injection?
### 什么是依赖注入？

[Dependency injection](https://en.wikipedia.org/wiki/Dependency_injection) is a
design pattern wherein classes declare their dependencies as arguments instead
of creating those dependencies directly. For example, a client that wishes to
call a service should not have to know how to construct the service, rather,
some external code is responsible for providing the service to the client.

依赖注入是一种设计模式，即在类中将它的依赖作为参数声明出来，而不是直接创建它的依赖。
例如，一个客户端希望调用某个服务，它不应该知道如何创建该服务，而是一些外部代码会负责将
该服务提供给该客户端。

Here's a simple example of code that *does not* use dependency injection:

以下是一个*不*使用依赖注入的简单例子：

```java {.bad}
class Foo {
  private Database database;  // We need a Database to do some work
                              // 我们需要一个数据库干点啥

  Foo() {
    // Ugh. How could I test this? What if I ever want to use a different
    // database in another application?
    // 这怎么能测试呢？如果我希望在另一个应用中使用不同的数据库呢？
    this.database = new Database("/path/to/my/data");
  }
}
```

The `Foo` class above creates a fixed `Database` object directly. This prevents
this class from being used with other `Database` objects and does not allow the
real database to be swapped out for a testing database in tests. Instead of
writing untestable or inflexible code, you can use dependency injection pattern
to address all these issues.

上面描述的类`Foo`直接创建了一个固定的 `Database` 对象。这一操作使得该类不可能使用其他的
`Database` 对象，同时也不允许在测试时更换一个测试数据库。我们可以使用依赖注入模式，避免
写出这种无法变动且不可测试的代码。

Here's the same example, this time using dependency injection:

以下时是使用了依赖注入的代码例子：

```java {.good}
class Foo {
  private Database database;  // We need a Database to do some work
                              // 我们需要一个数据库干点啥

  // The database comes from somewhere else. Where? That's not my job, that's
  // the job of whoever constructs me: they can choose which database to use.
  // 数据库由外部引入，具体的实例并不是我要关心的，而是调用我的类关心的。它们可以选择
  // 具体使用哪个数据库
  Foo(Database database) {
    this.database = database;
  }
}
```

The `Foo` class above can be used with any `Database` objects since `Foo` has no
knowledge of how the `Database` is created. For example, you can create a test
version of `Database` implementation that uses an in-memory database in tests to
make the test hermetic and fast.

上面描述的类`Foo`可以使用任意的`Database`对象，因为`Foo`并不关心`Database`的创建过程
。例如，你可以创建一个测试版本的 `Database` 如就在内存中的简单数据库，使得测试可以快速
进行，同时保证自身的封闭性。

The [Motivation](Motivation) page explains why applications should use the
dependency injection pattern in more detail.

[动机](Motivation) 页面详细解释了为什么应用应该使用依赖注入方式。

## Core Guice concepts
## Guice的核心概念

### @Inject constructor
### @Inject 构造器

Java class constructors that are annotated with `@Inject` can be called by Guice
through a process called
[constructor injection](Injections#constructor-injection), during which the
constructors' arguments will be created and provided by Guice.

Java类的构造方法，一旦被 `@Inject` 注解之后，就可以被Guice调用。该过程称为
[构造方法注入](Injections#constructor-injection)，它的参数会被Guice实例化后提供。

Here is an example of a class that uses constructor injection:

以下是一个使用了构造方法注入的例子：

```java
class Greeter {
  private final String message;
  private final int count;

  // Greeter declares that it needs a string message and an integer
  // representing the number of time the message to be printed.
  // The @Inject annotation marks this constructor as eligible to be used by
  // Guice.
  // Greeter声明它需要一个字符串和一个整数代表该字符串输出的次数。
  // @Inject 注解标记了这个构造函数需要被Guice注入。
  @Inject
  Greeter(@Message String message, @Count int count) {
    this.message = message;
    this.count = count;
  }

  void sayHello() {
    for (int i=0; i < count; i++) {
      System.out.println(message);
    }
  }
}
```

In the example above, the `Greeter` class has a constructor that is called when
application asks Guice to create an instance of `Greeter`. Guice will create the
two arguments required, then invoke the constructor. The `Greeter` class's
constructor arguments are its dependencies and applications use `Module` to tell
Guice how to satisfy those dependencies.

在该例子中， `Greeter` 类有一个构造方法，在应用要求 Guice 创建 `Greeter`  类实例的时候
会被调用，Guice会首先创建它要求的这两个参数，然后调用该构造函数。`Greeter` 类的构造方法
通过参数声明了它的依赖，然后应用会使用 `Module` 去告诉Guice如何满足这些依赖。

### Guice modules
### Guice 的 `Module`

Applications contain objects that declare dependencies on other objects, and
those dependencies form graphs. For example, the above `Greeter` class has two
dependencies (declared in its constructor):

应用通过图存放对象之间的依赖关系，例如，上面的例子`Greeter`在构造方法中声明了两个依赖。

*   A `String` object for the message to be printed
*   An `Integer` object for the number of times to print the message

*   一个 `String` 对象表示输出的消息
*   一个 `Integer` 对象限制输出消息次数

Guice modules allow applications to specify how to satisfy those dependencies.
For example, the following `DemoModule` configures all the necessary
dependencies for `Greeter` class:

Guice 模块允许应用指定如何满足它的依赖。例如，下面的`DemoModule`设置了所有`Greeter`
类的必须依赖。

```java
/**
 * Guice module that provides bindings for message and count used in
 * Guice 模块提供了消息和输出次数的绑定
 * {@link Greeter}.
 */
import com.google.inject.Provides;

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

`DemoModule` uses two of the supported methods in Guice:
`DemoModule` 使用了Guice中支持的两个方法:

*   [`@Provides` methods](ProvidesMethods)

*   Guice's Domain Specific Language (DSL) using the various [`bind`] methods
    exposed by `AbstractModule`
*   Guice 在`AbstractModule` 中使用的领域特定语言： [`bind`] 方法 

[`bind`]: https://google.github.io/guice/api-docs/latest/javadoc/com/google/inject/Binder.html

In a real application, the dependency graph for objects will be much more
complicated and Guice makes creating complex object easy by creating all the
transitive dependencies automatically.

在真实应用中，对象的依赖图会更加复杂，Guice通过自动创建了所有中间依赖简化了创建复杂对象
的过程。

### Guice injectors
### Guice 注入器

To bootstrap your application, you'll need to create a Guice [`Injector`] with
one or more modules in it. For example, a web server application might have a
`main` method that looks like this:

启动你的应用时，你需要创建一个Guice的注入器[`Injector`]，里面可以包含一个或者多个模块。
例如，一个web服务器应用可能会有这么一个main方法：

```java
public final class MyWebServer {
  public void start() {
    ...
  }

  public static void main(String[] args) {
    // Creates an injector that has all the necessary dependencies needed to
    // build a functional server.
    // 创建一个包含构建服务器所有必须依赖的注入器
    Injector injector = Guice.createInjector(
        new RequestLoggingModule(),
        new RequestHandlerModule(),
        new AuthenticationModule(),
        new DatabaseModule(),
        ...);
    // Bootstrap the application by creating an instance of the server then
    // start the server to handle incoming requests.
    // 启动应用的方法是创建一个服务器实例，并运行它的启动方法。
    injector.getInstance(MyWebServer.class)
        .start();
  }
}
```

The injector internally holds the dependency graphs described in your
application. When you request an instance of a given type, the injector figures
out what objects to construct, resolves their dependencies, and wires everything
together. To specify how dependencies are resolved, configure your injector with
[bindings](Bindings).

注入器内部会构建并持有你应用中描述的依赖图。当你请求获得一个给定类型的实例时，注入器会研究
构建哪些对象，并梳理它们的依赖，再将所有东西连在一起。为了指定依赖之间的关系，可以手动设置
[绑定](Bindings).

[`Injector`]: https://google.github.io/guice/api-docs/latest/javadoc/com/google/inject/Injector.html

## A simple Guice application
## 一个简单的Guice应用

The following is a simple Guice application with all the necessary pieces put
together:

以下是一个Guice的应用示例，将所有依赖的对象组合到一起：

```java
package guicedemo;

import static java.lang.annotation.RetentionPolicy.RUNTIME;

import com.google.inject.AbstractModule;
import com.google.inject.Guice;
import com.google.inject.Injector;
import com.google.inject.Key;
import com.google.inject.Provides;
import java.lang.annotation.Retention;
import javax.inject.Inject;
import javax.inject.Qualifier;

public class GuiceDemo {
  @Qualifier
  @Retention(RUNTIME)
  @interface Message {}

  @Qualifier
  @Retention(RUNTIME)
  @interface Count {}

  /**
   * Guice module that provides bindings for message and count used in
   * {@link Greeter}.
   * Guice 模块，提供了绑定消息和输出次数的信息。
   */
  static class DemoModule extends AbstractModule {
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

  static class Greeter {
    private final String message;
    private final int count;

    // Greeter declares that it needs a string message and an integer
    // representing the number of time the message to be printed.
    // The @Inject annotation marks this constructor as eligible to be used by
    // Guice.
    // `Greeter` 声明了它的依赖，然后@Inject注解告诉Guice帮构造方法填充参数
    @Inject
    Greeter(@Message String message, @Count int count) {
      this.message = message;
      this.count = count;
    }

    void sayHello() {
      for (int i=0; i < count; i++) {
        System.out.println(message);
      }
    }
  }

  public static void main(String[] args) {
    /*
     * Guice.createInjector() takes one or more modules, and returns a new Injector
     * instance. Most applications will call this method exactly once, in their
     * main() method.
     * Guice.createInjector() 输入一个或多个模块，并返回一个注入器。
     * 大多数应用都只会调用该方法一次，且在main()里面。
     */
    Injector injector = Guice.createInjector(new DemoModule());

    /*
     * Now that we've got the injector, we can build objects.
     * 拿到注入器之后就可以构建对象了。
     */
    Greeter greeter = injector.getInstance(Greeter.class);

    // Prints "hello world" 3 times to the console.
    greeter.sayHello();
  }
}
```

The `GuiceDemo` application constructed a small dependency graph using Guice
that is capable of building instances of `Greeter` class. Large applications
usually have many `Module`s that can build complex objects.

`GuiceDemo` 应用构建了一个小型的依赖图，并使用Guice构建`Greeter`类的实例。更大的应用
可能会有很多 `Module` 来构建复杂对象。

## What's next?
## 下一步

Read more on how to conceptualize Guice with a simple
[mental model](MentalModel).

学习Guice中的概念：[概念模型](MentalModel).