# Linked Bindings
# 关联绑定

Linked bindings map a type to its implementation. This example maps the
interface `TransactionLog` to the implementation `DatabaseTransactionLog`:

关联绑定会将一个类型和它的实现映射起来。如下面的例子，将接口 `TransactionLog` 
以及实现 `DatabaseTransactionLog` 绑定：

```java
public class BillingModule extends AbstractModule {
  @Provides
  TransactionLog provideTransactionLog(DatabaseTransactionLog impl) {
   return impl;
  }
}
```

Now, when you call `injector.getInstance(TransactionLog.class)`, or when the
injector encounters a dependency on `TransactionLog`, it will use a
`DatabaseTransactionLog`. Link from a type to any of its subtypes, such as an
implementing class or an extending class. You can even link the concrete
`DatabaseTransactionLog` class to a subclass:

现在，当你调用`injector.getInstance(TransactionLog.class)`，或者当注入器处理对
`TransactionLog`的依赖时，它会使用一个`DatabaseTransactionLog`。可以将一个类型
关联到它的子类型中，例如一个实现类或者继承的类，甚至可以将具体的
`DatabaseTransactionLog` 类映射到一个子类：

```java
    bind(DatabaseTransactionLog.class).to(MySqlDatabaseTransactionLog.class);
```

Linked bindings can also be chained:

关联绑定甚至可以是链式的：

```java
public class BillingModule extends AbstractModule {
  @Provides
  TransactionLog provideTransactionLog(DatabaseTransactionLog databaseTransactionLog) {
   return databaseTransactionLog;
  }

  @Provides
  DatabaseTransactionLog provideDatabaseTransactionLog(MySqlDatabaseTransactionLog impl) {
   return impl;
  }
}
```

In this case, when a `TransactionLog` is requested, the injector will return a
`MySqlDatabaseTransactionLog`.

在这个场景下，一旦要求`TransactionLog`的一个实例，注入器会返回一个
`MySqlDatabaseTransactionLog`。
