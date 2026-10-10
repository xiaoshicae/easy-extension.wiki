## 简介

* 一次调用要先确定"这个请求是谁"：命中哪个业务、哪些能力生效，之后的扩展点调用都基于这个结果。
* 这个结果叫 **`Resolution`**：对匹配参数解析一次得到的**不可变快照**，线程安全。
* 把 `Resolution` 绑定到当前线程叫**绑定**(`Binding`)，`@ExtensionInject` 注入的代理每次调用都读取当前线程的绑定。
* 一句话：**在一次调用开始的地方绑定一次，调用栈里任何地方的扩展点都会读到它。** 绑定属于当前线程。
* 3.x 的 `ISessionManager.initSession / removeSession` 已删除。

完整说明见主仓库的 [绑定指南 doc/binding.md](https://github.com/xiaoshicae/easy-extension/blob/main/doc/binding.md)。

```
入口(HTTP 请求 / RPC / 消息 / 定时任务 / 测试)
   │  绑定(Spring MVC 由 starter 自动完成，其他入口自己写一行)
   ▼
解析一次：选出业务 + 判断各个能力是否生效  →  不可变的 Resolution 快照，压入当前线程的绑定栈
   ▼
业务代码 ──► 注入的扩展点 / context.first(..) ──► 读栈顶的 Resolution ──► 调用选中的实现
   ▼
调用结束：栈回到上一个绑定
```

## 写法速查

| 场景 | 写法 | 版本 |
|---|---|---|
| Spring MVC 请求 | 声明一个 `MatcherParamResolver` Bean，starter 自动绑定 | 4.0 |
| 一段代码以某个业务运行(消息、定时任务、RPC、测试) | `context.runWith(param, () -> ...)`，要返回值用 `context.callWith(param, () -> ...)` | 4.1 |
| 代码块会抛受检异常 | `try (Binding b = context.bind(param)) { ... }` | 4.0 |
| 把绑定带到线程池 | `pool.submit(context.wrap(task))`，或 `context.executor(pool)` | 4.1 |
| Spring 的 `@Async` / `applicationTaskExecutor` | `easy-extension.async-propagation=true` | 4.1 |
| 已有 `Resolution`，在另一个线程里用 | `context.runWith(resolution, () -> ...)`(4.0 用 `bind(resolution)`) | 4.1 |
| 不确定当前有没有绑定 | `context.isBound()`；`context.current()` 可以直接打印业务和解析链 | 4.1 |

## Spring MVC：提供 MatcherParamResolver

声明一个 `MatcherParamResolver<T>` Bean，告诉框架如何从 HTTP 请求构造匹配参数，**无需手写 Interceptor**：

```java
@Configuration
public class MatcherParamConfig {

    @Bean
    public MatcherParamResolver<OrderMatchParam> orderMatchParamResolver() {
        return request -> {
            String bizCode = request.getParameter("bizCode");
            String abilityCodes = request.getParameter("abilityCodes");
            return new OrderMatchParam(bizCode,
                    abilityCodes == null ? List.of() : List.of(abilityCodes.split(",")));
        };
    }
}
```

**身份只是一个业务码时更简单**：不用自己的参数类型，业务和能力实现 `Matcher<String>`，业务 `match` 自己的 code(见 [业务](业务))：

```java
@Bean MatcherParamResolver<String> resolver() { return request -> request.getHeader("X-Biz-Code"); }

@Business(code = "biz.retail")
public class RetailBusiness implements Matcher<String>, FreightCalcExtension {
    public boolean match(String code) { return "biz.retail".equals(code); }
    ...
}
```

### 一次请求的处理流程

1. **`preHandle`**：`MatcherParamResolver` 从请求构造匹配参数，框架解析它(确定业务，对挂载的每个能力**立即**调用 `match`)，把 `Resolution` 绑定到处理线程；
2. 控制器、`@ControllerAdvice`、视图渲染都在这个绑定下运行，注入的扩展点读到的就是本请求的业务；
3. **`afterCompletion`** 解绑。处理方法返回异步结果(`DeferredResult`、`Callable`)时，在 `afterConcurrentHandlingStarted` 就解绑，异步分发回来时在新线程上重新绑定；
4. 兜底过滤器(`easy-extension.enable-session-auto-cleanup`，缺省 `true`)在请求结束时清掉线程上残留的绑定，防止线程池复用时串号。

**不在覆盖范围内**：Servlet 过滤器(包括 Spring Security 的过滤器链)、自己开的线程、容器的错误页分发。在这些地方用扩展点，请自己 `runWith`。

### 圈定绑定范围

不是每个接口都要走扩展点。范围外的接口不调用 resolver、不绑定，也不要求带身份；范围内的接口，没匹配到业务在严格模式下会报错，所以不用扩展点的接口(健康检查、管理后台、普通查询)要排除：

```yaml
easy-extension:
  session-include-path-patterns: [/api/**]                 # 4.1：只绑定这些路径，缺省全部
  session-exclude-path-patterns: [/api/ping, /actuator/**] # 这些路径不绑定(先包含，再排除)
```

### 注意事项

* **只能有一个 `MatcherParamResolver` Bean**，所有接口产出同一种类型 `T`。
* **不要在 resolver 里读请求体**(`getInputStream()` / `getReader()`)：请求体只能读一次，读过之后控制器的 `@RequestBody` 拿不到内容。请求头、查询参数、表单参数(`getParameter`)是安全的。业务身份只在 JSON 请求体里时，把该路径排除，在控制器里反序列化之后 `context.callWith(param, () -> ...)`。
* 严格模式下没匹配到业务，`preHandle` 抛 `ResolutionException`，缺省按 500 处理；想返回 4xx，写一个处理 `ResolutionException` 的 `@ExceptionHandler`。
* **快照语义**：能力是否生效在解析时就已确定，`Resolution` 不要跨请求缓存。

### 在日志里看到绑定(4.1)

```
INFO  [Easy Extension] HTTP binding is on: for Spring MVC requests matching [/**] (excluding [/health/**]), the MatcherParamResolver bean derives the param, ...
DEBUG [Easy Extension] bound GET /api/order/checkout to thread [http-nio-8080-exec-1], business [biz.retail]; unbound when the request completes
```

第二行需要 `logging.level.io.github.xiaoshicae.extension.spring.boot.autoconfigure.web=DEBUG`。没有声明 `MatcherParamResolver` 时，启动日志会提示 HTTP 请求没有绑定业务。

## 其他入口：runWith / callWith

starter 只认识 Spring MVC。其他入口都是同一个模式：**从入口收到的数据构造 `param`，在真正执行业务的线程上 `runWith`**(4.1)：

```java
@Autowired
private ExtensionContext<OrderMatchParam> context;

// 消息消费
@KafkaListener(topics = "orders")
public void onOrder(OrderMessage msg) {
    context.runWith(new OrderMatchParam(msg.getBizCode(), List.of()), () -> orderService.handle(msg));
}

// 定时任务：逐个业务执行
@Scheduled(cron = "0 0 2 * * *")
public void settle() {
    for (String bizCode : bizCodes) {
        context.runWith(new OrderMatchParam(bizCode, List.of()), () -> settlement.run());
    }
}

// 要返回值
BigDecimal freight = context.callWith(param, () -> freightCalc.calcFreight(ctx));
```

代码块会抛受检异常时，用 `try (Binding b = context.bind(param)) { ... }`，`try` 结束自动解绑。

* 绑定可以**嵌套**：结束时恢复上一个绑定。
* 绑定属于打开它的线程，必须在同一个线程上关闭。
* **RPC** 跨进程传的是业务身份(`param` 的字段，例如放进请求头/metadata)，不是 `Resolution`(进程内快照，不可序列化)，服务端入口用它构造 `param` 再 `runWith`。
* **响应式(WebFlux)** 不适用 ThreadLocal：显式传递 `Resolution`，在用到扩展点的那一步 `context.callWith(resolution, ...)`。

## 换线程

绑定**不会自动传给**新线程、线程池任务、`@Async`、`CompletableFuture`。交接方式(4.1)：

```java
pool.submit(context.wrap(() -> notifier.send()));                        // 包一个任务
CompletableFuture.supplyAsync(() -> compute(), context.executor(pool));  // 包一个线程池，每个任务沿用提交者的绑定

Resolution r = context.current();                                        // 手动：取出来，在目标线程里 runWith
pool.submit(() -> context.runWith(r, () -> compute()));
```

Spring 管理的线程池：设置 `easy-extension.async-propagation=true`，`@Async` 和 `applicationTaskExecutor` 的任务就会沿用提交者的绑定；自己创建的 `ThreadPoolTaskExecutor` 用 `executor.setTaskDecorator(new ExtensionTaskDecorator(context))`。

* 绑定在**提交任务的那一刻**捕获，任务看到的是那一刻的快照。
* 提交时线程上没有绑定，任务就不绑定，之后调用扩展点会得到 `NO_BINDING`。
* 池线程上的绑定在任务结束时一定被清掉，不会漏给下一个任务。

## 排查 NO_BINDING

`ResolutionException`(`NO_BINDING`)表示当前线程没有绑定，逐条检查：

1. 这条调用的入口是什么？Spring MVC 请求会自动绑定(前提是声明了 `MatcherParamResolver`，看启动日志有没有 `HTTP binding is on`)，其他入口要自己 `runWith`；
2. 是不是在 Servlet 过滤器、自己的线程/线程池里？换线程要交接；
3. 路径是否被 `session-exclude-path-patterns` 排除，或不在 `session-include-path-patterns` 里？
4. 在可疑位置调用 `context.isBound()`；`context.current()` 可以直接打印(`Resolution[business=..., chain=[...]]`)；
5. 打开 `Resolver` 和 web 包的 DEBUG 日志，看每个请求绑定了谁。

按异常的 `reason()` 判断类型(`e.reason() == ResolutionException.Reason.NO_BINDING`)，不要匹配异常信息的文本，4.1 起信息内容有调整。

***

下一章: [扩展点注入](扩展点注入) &nbsp; 上一章: [业务](业务)
