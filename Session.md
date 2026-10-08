## 简介

* 一次请求要先确定"这个请求是谁"：命中哪个业务、哪些能力生效，之后的扩展点调用都基于这个结果。
* 4.0 中这个结果叫 **`Resolution`**：对匹配参数解析一次得到的**不可变快照**，线程安全。
* 把 `Resolution` 绑定到当前线程叫 **`Binding`**，`@ExtensionInject` 注入的代理每次调用都读取当前线程的绑定。
* 3.x 的 `ISessionManager.initSession / removeSession` 已删除。

## Spring Web：提供 MatcherParamResolver 即可

提供一个 `MatcherParamResolver<T>` Bean，告诉框架如何从 HTTP 请求构造匹配参数。框架会在每个 Spring MVC 请求开始时解析并绑定、结束时解绑，**无需手写 Interceptor**：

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

匹配参数通常从请求头、路径或登录用户中构造。

### 一次请求的处理流程

1. 请求进入，框架拦截器调用 `MatcherParamResolver.resolve(request)` 得到匹配参数；
2. 解析：确定业务(严格模式下必须恰好一个)，对业务挂载的每个能力**立即**调用 `match`，按 `abilities` 顺序得到解析链，生成 `Resolution`；
3. 绑定到当前线程；
4. 业务代码调用 `@ExtensionInject` 注入的扩展点，代理读取当前绑定，选出实现并调用；
5. 请求结束(`afterCompletion`)解绑。

几点说明：

* **异步请求**：请求转交给其他线程处理时(Spring MVC 异步)，当前线程上的绑定会被解绑；异步分派回来时会在新线程上重新解析绑定。
* **排除路径**：不需要业务身份的路径用 `easy-extension.session-exclude-path-patterns` 排除(Ant 风格)，例如 `/actuator/**`、管理后台路径。严格模式下这一点尤其重要，否则这些请求会因为没有业务匹配而报错。
* **兜底清理**：`easy-extension.enable-session-auto-cleanup`(缺省 `true`)在请求结束时清空线程上残留的绑定，防止线程池复用时串号。
* **快照语义**：能力是否生效在解析时就已确定，`Resolution` 是那一刻的快照，**不要跨请求缓存**。
* 响应式(WebFlux)栈不会自动绑定，请显式传递 `Resolution`。

## 手动绑定

非 Web 场景(消息消费、定时任务、非 Spring)用 `bind`，`try-with-resources` 结束时自动解绑：

```java
@Autowired
private ExtensionContext<OrderMatchParam> context;

public void consume(OrderMessage msg) {
    try (Binding binding = context.bind(new OrderMatchParam(msg.getBizCode(), List.of()))) {
        orderService.handle(msg);   // 里面的 @ExtensionInject 代理都基于这次绑定
    }
}
```

* 绑定可以**嵌套**：`close` 时恢复上一个绑定；重复 `close` 是幂等的。
* 绑定属于打开它的线程，必须在同一个线程上关闭。
* 没有任何绑定时调用注入的代理，抛 `ResolutionException(NO_BINDING)`。

## 跨线程传递

`Resolution` 不可变、线程安全，可以直接传给其他线程，在目标线程上 `bind(resolution)`：

```java
Resolution resolution = context.current();          // 当前线程的解析结果
executor.submit(() -> {
    try (Binding b = context.bind(resolution)) {     // 在子线程上复用同一份解析结果
        notifyService.send(order);
    }
});
```

也可以完全不依赖线程绑定：`context.resolve(param)` 直接返回 `Resolution`，再用 `resolution.first(...)` / `resolution.all(...)` 调用。

***

下一章: [扩展点注入](扩展点注入) &nbsp; 上一章: [业务](业务)
