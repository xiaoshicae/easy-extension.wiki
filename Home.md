# 框架简介

Easy Extension 是一个 Java 扩展点框架，解决`复杂系统的扩展性问题`：一个系统接入多个业务方，每个业务方都有定制逻辑时，用**扩展点**替代散落各处的 if-else。适用于电商交易、履约等多接入方的中台系统。

> 本 Wiki 对应 **4.x**（当前 4.1.1）。4.0 与 3.x 不兼容，从 3.x 升级请看 [升级指南](升级指南)；4.1 与 4.0 二进制兼容。

## 🧩 核心概念

<img src="https://raw.githubusercontent.com/xiaoshicae/easy-extension/main/doc/concept.svg" alt="核心概念">

| 概念 | 注解 | 说明 |
|---|---|---|
| 扩展点 | `@ExtensionPoint` | 接口契约，规定"做什么"(运费计算、订单校验……) |
| 能力 | `@Ability` | 可被多个业务复用的实现(包邮、VIP 券……)，实现 `Matcher<T>` 决定何时生效 |
| 业务 | `@Business` | 接入方(零售、生鲜……)，实现 `Matcher<T>` 识别请求，`abilities` 挂载能力，也可以自己实现扩展点 |
| 默认实现 | `@DefaultImplementation` | 兜底。每个扩展点都有，保证永远可调用 |

一个请求进来，框架完成：**匹配业务 → 判断各能力是否生效 → 按 `abilities` 顺序排列 → 调用第一个实现了该扩展点的**，都没有实现时走默认实现。

<img src="https://raw.githubusercontent.com/xiaoshicae/easy-extension/main/doc/how-it-works.svg" alt="运行流程">

## ✨ 4.0 变化

* **位置即优先级**：`@Business(abilities = {FreeShippingAbility.class, Self.class})`，不再有数字 priority 和 `"code::n"` 字符串。
* **按扩展点兜底**：`@DefaultImplementation` 可以有多个，每个扩展点至多一个；只有 `void` 方法的扩展点由框架提供空实现。
* **零配置**：自动扫描 Spring Boot 应用所在的包；提供一个 `MatcherParamResolver` Bean，框架自动为每个请求绑定/解绑业务身份。
* **启动期校验**：缺少兜底、code 重复、`abilities` 引用不存在等装配错误在启动时一次性报出，不再静默回落。
* **不可变上下文**：`ExtensionContext` 构建后不可变；`Resolution` 是线程安全的快照，可以显式传递。
* **core 零 Spring 依赖**：只依赖 JDK 21 和 slf4j，非 Spring 项目同样可用。

## 🆕 4.1 新增

* `context.runWith(param, ...)` / `callWith(...)`：一行完成绑定、执行、解绑，适用于 RPC、消息、定时任务、测试等任意入口。
* `context.wrap(task)` / `context.executor(pool)` / `easy-extension.async-propagation=true`：把绑定带到线程池和 `@Async`。
* `context.isBound()`，`Resolution` 可直接打印；启动日志说明 HTTP 绑定的生效范围。
* `easy-extension.session-include-path-patterns`：只对指定路径绑定业务身份。

详见 [Session](Session)。

## ⭐️ 快速接入

需要 **JDK 21**、**Spring Boot 4.x**(非 Spring 项目见 [非Spring使用](非Spring使用))。

```xml
<dependency>
    <groupId>io.github.xiaoshicae</groupId>
    <artifactId>easy-extension-spring-boot-starter</artifactId>
    <version>4.1.1</version>
</dependency>
```

扩展点、能力、业务、默认实现会从 Spring Boot 应用所在的包**自动扫描**；分布在其他包(例如其他模块)时，用 `@ExtensionScan(basePackages = "...")` 补充：

```java
@SpringBootApplication
@ExtensionScan(basePackages = "com.example.order")   // 可选，仅补充扫描范围
public class Application { ... }
```

接入只需五步：定义[扩展点](扩展点)及默认实现 → 定义[能力](能力) → 定义[业务](业务) → 提供 `MatcherParamResolver`([Session](Session)) → 用 `@ExtensionInject` [注入使用](扩展点注入)。

## 🔖 配置

```yaml
easy-extension:
  # 是否允许未知业务，默认 false(严格模式)
  # false: 每个请求必须恰好匹配一个业务，未匹配或匹配多个均抛出 ResolutionException
  # true:  未匹配时所有扩展点走默认实现；匹配多个时按 business-match-order 选择
  allow-unknown-business: false
  # 放行模式下多个业务同时匹配时，按业务 code 的顺序选择
  business-match-order: []
  # 只对这些路径绑定业务身份(Ant 风格)，缺省全部(4.1)
  session-include-path-patterns: []
  # 不绑定业务身份的路径(Ant 风格)，例如健康检查；在包含之后排除
  session-exclude-path-patterns:
    - /actuator/**
  # 让 @Async / applicationTaskExecutor 的任务沿用提交者的业务绑定，默认 false(4.1)
  async-propagation: false
  # 请求结束时兜底清理线程上残留的绑定，默认 true
  enable-session-auto-cleanup: true
  # 匹配参数类型，缺省由 Matcher<T> 的泛型推导
  # matcher-param-type: com.example.OrderMatchParam

logging:
  level:
    # 打印每次请求匹配的业务和能力(取代 3.x 的 enable-log)
    io.github.xiaoshicae.extension.core.internal.Resolver: DEBUG
```

管理后台的配置见 [管理后台](管理后台)。

## 📖 文档目录

* [扩展点](扩展点)：扩展点与默认实现。
* [能力](能力)：能力定义、依赖与互斥。
* [业务](业务)：业务定义、`abilities` 顺序、严格模式、按 code 直达业务。
* [Session](Session)：请求绑定、各种入口的写法、换线程、排查 `NO_BINDING`。
* [扩展点注入](扩展点注入)：`@ExtensionInject` 注入与编程式调用。
* [冲突解决策略](冲突解决策略)：多个实现时选谁，以及如何排查。
* [样例分析](样例分析)：用完整样例逐个分析请求结果。
* [多业务场景](多业务场景)：多个业务同时匹配、同一请求多个身份。
* [管理后台](管理后台)：启用、安全配置与功能。
* [非Spring使用](非Spring使用)：不依赖 Spring 的编程式装配。
* [升级指南](升级指南)：对照表与迁移步骤。
* [其它](其它)：设计说明与常见问题。

## 🔗 相关链接

* [GitHub](https://github.com/xiaoshicae/easy-extension) · [完整样例](https://github.com/xiaoshicae/easy-extension-sample) · [CHANGELOG](https://github.com/xiaoshicae/easy-extension/blob/main/CHANGELOG.md) · [Go 版本](https://github.com/xiaoshicae/go-easy-extension)

***

* 下一章: [扩展点](扩展点)
