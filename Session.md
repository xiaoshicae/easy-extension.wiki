## 简介
* session是一次请求的上下文信息，在扩展点调用前，需要进行业务和能力是否生效的判断调用 (即调用match判断是否生效)。
* session本质是个threadlocal定义的属性，因此处理完成后建议手动remove(当然框架在session init时候也会remove一下，避免代码逻辑忘记remove)。
* session根据使用的框架进行自定义实现，例如spring-mvc可以通过Interceptor实现。


## 示意图
<img src="https://github.com/xiaoshicae/easy-extension-sample/blob/3ddc50b0115747fe707b679916b7b48e06f96e90/doc/global-arc.png" width="1000" height="500">
## Session实现demo
```java

/**
 * web请求的Interceptor
 * 在请求处理前，准备好生效匹配的参数<MatchParam>
 * 传给EasyExtension的ISessionManager进行管理，后续扩展点调用是会遍历判断哪个业务和哪些能力生效(即调用match判断是否生效)
 */
@Component
public class WebInterceptorConfigurer implements WebMvcConfigurer {

    @Resource
    private ISessionManager<MatchParam> sessionManager;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        HandlerInterceptor interceptor = new HandlerInterceptor() {

            // 请求开始前需要初始化session
            // 注入匹配参数，用于Business生效匹配
            @Override
            public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
                String name = request.getParameter("name") != null ? request.getParameter("name").trim() : "unknown";
                String value = request.getParameter("value") != null ? request.getParameter("value").trim() : "unknown";
                sessionManager.initSession(new MatchParam(name, value));
                return true;
            }

            // 请求结束后需要清空session
            @Override
            public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
                sessionManager.removeSession();
            }
        };

        registry.addInterceptor(interceptor).addPathPatterns("/api/**");
    }
}
```


***
下一章: [扩展点注入](https://github.com/xiaoshicae/easy-extension/wiki/%E6%89%A9%E5%B1%95%E7%82%B9%E6%B3%A8%E5%85%A5) &nbsp; 上一章: [业务](https://github.com/xiaoshicae/easy-extension/wiki/%E4%B8%9A%E5%8A%A1)



