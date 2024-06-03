# 以SpringBoot项目为例

## 可以实现的扩展效果
```java
@RestController
@RequestMapping("/api")
public class DemoController {

    // 扩展点(不同业务会注入不同实现)
    @ExtensionInject
    private MyExtension myExtention;

    @GetMapping("/process")
    public String process() throws Exception {
        // 预期返回结果:
        //   业务A 返回 "businessA do something"
        //   业务B 返回 "businessB do something"
        //   未匹配到任何业务 返回 "default do something"
        return myExtention.doSomething();
    }
}
```

## demo实现步骤

### 1. maven引入
```xml
<dependency>
  <groupId>io.github.xiaoshicae</groupId>
  <artifactId>easy-extension-spring-boot-starter</artifactId>
  <version>1.0.1</version>
</dependency>
```

### 2. 定义系统扩展点
```java
import io.github.xiaoshicea.core.annotation.ExtensionPoint;

// 扩展点需要标注ExtensionPoint注解，以便spring容器扫包读取
@ExtensionPoint
public interface MyExtension {
    String doSomething();
}
```

### 3. 定义用于业务身份和能力匹配的参数 
```java
@Data
@AllArgsConstructor
public class MyParam {
    private final String p1;
}
```

### 4. 为系统提供Default能力实现
```java
import org.springframework.stereotype.Component;
import io.github.xiaoshicae.extension.core.BaseDefaultAbility;

// 默认能力，在所有扩展点都没命中的情况下，会走系统提供的默认扩展点实现
// 需要增加Component注解，以便spring扫包读取
@Component
public class DefaultAbility extends BaseDefaultAbility<MyParam> implements MyExtension {
    @Override
    public String doSomething(){
        return "default do something";
    }
}
```

### 5. 不同业务方对接口的实现
* 业务A定义
```java
import io.github.xiaoshicae.extension.core.business.AbstractBusiness;
import your.extenison.MyExtension; // 替换成你的扩展点路径

@Component
public class BusinessA extends AbstractBusiness<MyParam> implements MyExtension {
    // 业务身份code
    private static final String businessCode = "x.business.a";

    // 业务实现的扩展点优先级，数值越小优先级越高
    private static final Integer businessPriority = 100;

    @Override
    public String code() {
        return businessCode;
    }

    @Override
    public Integer priority() {
        return businessPriority;
    }

    // p1 == "a" 会匹配到该业务身份
    @Override
    public Boolean match(MyParam p) {
        return p.gP1().equals("a");
    }

    // 挂载了预售能力(后续复杂场景demo会用到)
    @Override
    public List<UsedAbility> usedAbilities() {
        return null;
    }

    // 业务自定义扩展点实现
    @Override
    public String doSomething() {
        return "businessA do something";
    }
}
```
* 业务B定义
```java
import io.github.xiaoshicae.extension.core.business.AbstractBusiness;
import your.extenison.MyExtension; // 替换成你的扩展点路径

@Component
public class BusinessB extends AbstractBusiness<MyParam> implements MyExtension {
    // 业务身份code
    private static final String businessCode = "x.business.b";

    // 业务实现的扩展点优先级，数值越小优先级越高
    private static final Integer businessPriority = 100;

    @Override
    public String code() {
        return businessCode;
    }

    @Override
    public Integer priority() {
        return businessPriority;
    }

    // p1 == "a" 会匹配到该业务身份
    @Override
    public Boolean match(MyParam p) {
        return p.gP1().equals("b");
    }

    // 挂载了预售能力(后续复杂场景demo会用到)
    @Override
    public List<UsedAbility> usedAbilities() {
        return null;
    }

    // 业务自定义扩展点实现
    @Override
    public String doSomething() {
        return "businessB do something";
    }
}
```

### 6. interceptor定义(每次请求都需要识别业务身份)
* 定义拦截器
```java
public class BusinessInterceptor implements HandlerInterceptor {
    @Resource
    private ISessionManager<MyParam> sessionManager;


    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 获取入参数
        String p1 = StringUtils.defaultString(request.getParameter("p1"));
        // 初始化session
        sessionManager.initSession(new MyParam(p1));
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
        //  清空session
        sessionManager.removeSession();
    }
}
```
* 注册拦截器
```java
@Configuration
public class WebInterceptorConfigurer implements WebMvcConfigurer {
    @Resource
    private BusinessInterceptor interceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(interceptor).addPathPatterns("/**").excludePathPatterns("/favicon.ico");
    }
}
```


### 7. 发起请求进行验证
```http
request:   GET http://127.0.0.1:8080/api/process?p1=a
response:  "businessA do something"

request:   GET http://127.0.0.1:8080/api/process?p1=b
response:  "businessB do something"

request:   GET http://127.0.0.1:8080/api/process?p1=c
response:  "default do something"
```


