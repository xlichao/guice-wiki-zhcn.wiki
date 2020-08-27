## Overview
## 概述

Guice is a lightweight
[dependency injection (DI)](https://en.wikipedia.org/wiki/Dependency_injection)
framework for Java.

Guice是一个轻量级的Java
[依赖注入 (DI)](https://en.wikipedia.org/wiki/Dependency_injection)
框架。

There are many advantages to using dependency injection, but doing so manually
often leads to a large amount of boilerplate code to be written.
[Guice](http://go/guice) is a framework that makes it possible to write code
that uses dependency injection without the hassle of writing much of that
boilerplate code, as further detailed in this page on
[Motivation](https://github.com/google/guice/wiki/Motivation).

引入依赖注入有很多好处，不过手动完成依赖注入，会引入很多八股代码。
[Guice](http://go/guice)是一个能够帮助你减轻八股代码负担的框架，在
[动机](Motivation)中有更多关于依赖注入的细节。

Put simply, Guice alleviates the need for factories and the use of `new` in your
Java code. Think of Guice's `@Inject` as the new `new`. You will still need to
write factories in some cases, but your code will not depend directly on them.
Your code will be easier to change, unit test and reuse in other contexts.

简单来说，Guice避免了你在代码中使用工厂甚至是`new`，你甚至可以将Guice的 `@Inject`
注解当作新的`new`。有时候你可能还是需要写一些工厂类，不过你的代码不会直接依赖于它们。
你的代码会更容易修改，做单元测试，以及重用在其他场合。

Guice embraces Java's type safe nature, especially when it comes to features
introduced in Java 5 such as generics and annotations. You might think of Guice
as filling in missing features for core Java. Ideally, the language itself would
provide most of the same features, but until such a language comes along, we
have Guice.

Guice 充分利用了Java类型安全的特质，尤其是在 Java 5 中引入的泛型和注解。你可能会认为
Guice 填补了 Java 核心中缺失的很多功能。理想情况下，语言本身应该提供大多数的这些功能，
不过在这种牛逼的语言出现之前，还好我们有Guice。

Guice helps you design better APIs, and the Guice API itself sets a good
example. Guice is not a kitchen sink. We justify each feature with at least
three use cases. When in doubt, we leave it out. We build general functionality
which enables you to extend Guice rather than adding every feature to the core
framework.

Guice 帮助你设计更好的API，其实Guice的API本身就是一个很好的例子。Guice不是厨房洗碗池，
我们使用至少三个例子去评估每一个特性。对于任何有疑问的特性，我们宁愿放弃。我们构建了
通用的功能，使你能够扩展Guice，而不是将所有特性都放进核心框架之内。

Guice aims to make development and debugging easier and faster, not harder and
slower. In that vein, Guice steers clear of surprises and magic. You should be
able to understand code with or without tools, though tools can make things even
easier. When errors do occur, Guice goes the extra mile to generate helpful
messages.

Guice的目的是让开发和调试更好更快，而不是更难更慢。出于这种考虑，Guice避开了所有的惊喜
和魔法。无论是否使用工具，你都应该能够理解代码，因为工具应该是将事情变得更简单。出错时，
Guice会多走几步，给你更多有用的信息。