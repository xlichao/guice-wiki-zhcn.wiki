# Bindings
# 绑定

_Overview of bindings in Guice_

_Guice绑定概览_

The injector's job is to assemble graphs of objects. You request an instance of
a given type, and it figures out what to build, resolves dependencies, and wires
everything together. To specify how dependencies are resolved, configure your
injector with bindings.

注入器负责根据依赖图构建对象。你只需要请求一个指定对象的实例，然后Guice就会去研究如何构建
，解析依赖，并且将所有东西拼起来。使用绑定去设置注入器，相当于告诉它如何解析依赖。

## Creating Bindings
## 创建绑定

To create bindings, extend `AbstractModule` and override its `configure` method.
In the method body, call `bind()` to specify each binding. These methods are
type checked so the compiler can report errors if you use the wrong types. Once
you've created your modules, pass them as arguments to `Guice.createInjector()`
to build an injector.

创建绑定可以通过实现`AbstractModule`并覆写它的`configure`方法实现。在方法内部，调用
`bind()`来指定每个绑定，这些方法会检查类型，所以如果你使用了错误的类型，会被编译器发现
。只要你创建了你的模块，将模块传递给`Guice.createInjector()`即可获得注入器。

Use modules to create [linked bindings](LinkedBindings),
[instance bindings](InstanceBindings), [@Provides methods](ProvidesMethods),
[provider bindings](ProviderBindings),
[constructor bindings](ToConstructorBindings) and
[untargetted bindings](UntargettedBindings).

使用模块来创建 [关联绑定](LinkedBindings),
[实例绑定](InstanceBindings), [@Provides 方法](ProvidesMethods),
[提供者绑定](ProviderBindings),
[构造方法绑定](ToConstructorBindings) and
[无目标绑定](UntargettedBindings).

## More Bindings
## 更多绑定方式

In addition to the bindings you specify the injector includes
[built-in bindings](BuiltInBindings). When a dependency is requested but not
found it attempts to create a [just-in-time binding](JustInTimeBindings). The
injector also includes bindings for the [providers](InjectingProviders) of its
other bindings.

除了你可以在注入器中指定的[内置绑定](BuiltInBindings)之外，如果一个依赖被使用了，但是
并没有找到，Guice会试图创建一个[just-in-time binding](JustInTimeBindings)。
注入器也涉及了将[提供者](InjectingProviders)和它其余的绑定对象绑定起来的行为。
