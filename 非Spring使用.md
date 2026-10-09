## 简介

`easy-extension-core` 只依赖 JDK 21 和 slf4j，可以在任何 Java 项目中使用。注解(`@ExtensionPoint`、`@Ability`、`@Business`、`@DefaultImplementation`)写法与 Spring 场景完全相同，区别只在于由你自己装配和绑定。

```xml
<dependency>
    <groupId>io.github.xiaoshicae</groupId>
    <artifactId>easy-extension-core</artifactId>
    <version>4.1.1</version>
</dependency>
```

## 装配

```java
ExtensionContext<MyParam> context = ExtensionContext.<MyParam>builder()
        .extensionPoint(Ext1.class, Ext2.class, Ext3.class)   // 扩展点(需要 @ExtensionPoint)
        .defaultImplementation(new ExtDefaultImpl())           // 默认实现(需要 @DefaultImplementation)
        .ability(new AbilityX())                               // 能力(需要 @Ability)
        .business(new BusinessA())                             // 业务(需要 @Business)
        .business(new BusinessB())
        .business(new BusinessC())
        .strict(false)                                         // 可选：未命中业务时走默认实现
        .build();
```

* `build()` **一次性校验**全部装配，任何错误都会抛 `RegistrationException`，整体失败；注册顺序不影响结果。
* 构建出的 `ExtensionContext` **不可变**、线程安全，可以全局共享。不支持运行期动态注册。

builder 的其他选项：

| 方法 | 说明 |
|---|---|
| `defaultImplementationFor(point, impl)` | 只为某一个扩展点注册默认实现，适合 lambda |
| `businessResolver(resolver)` | 按 code 直达业务，见 [业务](业务) |
| `businessSelector(selector)` | 非严格模式下多个业务匹配时的选择策略 |
| `matcherParamType(type)` | 显式指定匹配参数类型(缺省从 `Matcher<T>` 推导) |
| `ability(obj, userClass)` 等 | 对象是代理时，传入被代理的用户类(注解和扩展点从它读取) |

## 调用

```java
public String process(String name) {
    return context.callWith(new MyParam(name), () -> {           // 4.1：绑定、执行、解绑一步完成
        Ext1 ext1 = context.first(Ext1.class);                  // 第一个实现
        List<Ext3> ext3List = context.all(Ext3.class);          // 所有实现，最后是默认实现
        return ext1.doSomething1();
    });
}
```

4.0 或代码块会抛受检异常时，用 `try (Binding binding = context.bind(new MyParam(name))) { ... }`。

或者不使用线程绑定：

```java
Resolution resolution = context.resolve(new MyParam(name));
String s2 = resolution.first(Ext2.class).doSomething2();
```

完整示例见 [easy-extension-sample/none-spring-boot-sample](https://github.com/xiaoshicae/easy-extension-sample)。

***

下一章: [升级指南](升级指南) &nbsp; 上一章: [管理后台](管理后台)
