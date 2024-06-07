# 简单场景Demo演示(业务叠加能力)
* 完整demo代码可以参考: [easy-extension-sample](https://github.com/xiaoshicae/easy-extension-sample) 项目中的复杂样例Demo [spring-boot-sample-complex](https://github.com/xiaoshicae/easy-extension-sample/tree/master/spring-boot-sample-complex)

# 样例实现效果示意图
### 1. 系统扩展点 & 业务A和B的扩展点实现
<img src="https://raw.githubusercontent.com/xiaoshicae/easy-extension-sample/master/doc/overview.png"  width="600" />

### 2. 请求命中业务A时，扩展点实现执行最终效果
<img src="https://raw.githubusercontent.com/xiaoshicae/easy-extension-sample/master/doc/biza.png"  width="600" />

### 3. 请求命中业务B时，扩展点实现执行最终效果
<img src="https://raw.githubusercontent.com/xiaoshicae/easy-extension-sample/master/doc/bizb.png"  width="600" />

# 样例实现效果(代码示意)
```java
@RestController
@RequestMapping("/api")
public class Controller {
    // 动态注入扩展点1，不同业务和能力会有不同实现
    // 会根据匹配到的业务和挂载的扩展点，注入优先级最高的实现
    // 未匹配到任何业务和能力的实现，会走默认能力进行兜底
    @ExtensionInject
    private Ext1 ext1;

    // 动态注入扩展点2，不同业务会和能力有不同实现
    // 会根据匹配到的业务和挂载的扩展点，注入优先级最高的实现
    // 未匹配到任何业务和能力的实现，会走默认能力进行兜底
    @ExtensionInject
    private Ext2 ext2;

    // 动态注入扩展点3，不同业务会和能力有不同实现
    // 会根据匹配到的业务和挂载的扩展点，注入所有匹配到的实现
    // 包括默认能力
    @ExtensionInject
    private List<Ext3> ext3List;

    @RequestMapping("/process")
    public String process() {
        String s1 = ext1.doSomething1();
        String s2 = ext2.doSomething2();
        List<String> s3List = new ArrayList<>();
        for (Ext3 ext3 : ext3List) {
            s3List.add(ext3.doSomething3());
        }
        return String.format("res: ext1 = %s, ext2 = %s, ext3List = %s", s1, s2, Arrays.toString(s3List.toArray()));
    }
}
```

# 代码实现详细步骤

#### 1. maven引入
```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>io.github.xiaoshicae</groupId>
        <artifactId>easy-extension-spring-boot-starter</artifactId>
        <version>1.0.2</version>
    </dependency>
</dependencies>
```

#### 2. 定义系统扩展点
```java
// 扩展点1，需要@ExtensionPoint注解，以便spring包扫描识别
@ExtensionPoint
public interface Ext1 {
    String doSomething1();
}

// 扩展点2，需要@ExtensionPoint注解，以便spring包扫描识别
@ExtensionPoint
public interface Ext2 {
    String doSomething2();
}

// 扩展点3，需要@ExtensionPoint注解，以便spring包扫描识别
@ExtensionPoint
public interface Ext3 {
    String doSomething3();
}
```

#### 3. 定义用于业务身份和能力匹配的参数
```java
// 用于业务或者能力匹配的参数，通过Session传递给Business和Abibilty进行匹配判断
public class MyParam {
    private final String name;

    public MyParam(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}
```

#### 4. 为系统提供Default能力实现
```java
// 默认能力，必须实现所有@ExtensionPoint注解标注的扩展点
// 业务没有实现某个扩展点时，默认能力作为兜底实现
// 需要@Component注解，以便spring包扫描识别
@Component
public class DefaultAbility extends BaseDefaultAbility<MyParam> implements Ext1, Ext2, Ext3 {
    @Override
    public String doSomething1() {
        return "default doSomething1";
    }

    @Override
    public String doSomething2() {
        return "default doSomething2";
    }

    @Override
    public String doSomething3() {
        return "default doSomething3";
    }
}
```

#### 5. 不同业务方对接口的实现
```java

// 业务A，实现了扩展点1和扩展点2
// 需要@Component注解，以便spring包扫描识别
@Component
public class BusinessA extends AbstractBusiness<MyParam> implements Ext1, Ext2{
    // 业务A身份唯一标识
    @Override
    public String code() {
        return "x.business.a";
    }

    // 命中业务A的生效条件，通过Session传递下来进行匹配判断
    @Override
    public Boolean match(MyParam param) {
        return param != null && param.getName().equals("a");
    }

    // 优先级(复杂场景下，业务挂载了能力，可能存在扩展点冲突，需要通过优先级解决冲突)
    // 当前样例先忽略该方法
    @Override
    public Integer priority() {
        return 100;
    }

    // 业务A挂载了哪些能力
    @Override
    public List<UsedAbility> usedAbilities() {
        return List.of();
    }

    // 业务A实现了扩展点1
    @Override
    public String doSomething1() {
        return "businessA doSomething1";
    }

    // 业务A实现了扩展点2
    @Override
    public String doSomething2() {
        return "businessA doSomething2";
    }
}


// 业务B，实现了扩展点1和扩展点3
// 需要@Component注解，以便spring包扫描识别
@Component
public class BusinessB extends AbstractBusiness<MyParam> implements Ext1, Ext3{
    // 业务身B份唯一标识
    @Override
    public String code() {
        return "x.business.b";
    }

    // 命中业务B的生效条件，通过Session传递下来进行匹配判断
    @Override
    public Boolean match(MyParam param) {
        return param != null && param.getName().equals("b");
    }

    // 优先级(复杂场景下，业务挂载了能力，可能存在扩展点冲突，需要通过优先级解决冲突)
    // 当前样例先忽略该方法
    @Override
    public Integer priority() {
        return 100;
    }

    // 业务B挂载了哪些能力
    @Override
    public List<UsedAbility> usedAbilities() {
        return List.of();
    }

    // 业务B实现了扩展点1
    @Override
    public String doSomething1() {
        return "businessB doSomething1";
    }

    // 业务B实现了扩展点3
    @Override
    public String doSomething3() {
        return "businessB doSomething3";
    }
}
```


#### 6. interceptor定义(每次请求都需要识别业务身份)
* 定义拦截器
```java

@Component
public class Interceptor implements HandlerInterceptor {

    // 框架启动会自动注入ISessionManager，可以直接通过spring自动注入获取，
    @Resource
    private ISessionManager<MyParam> sessionManager;


    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 根据入参构造用于business和ability匹配的参数
        String name = request.getParameter("name") != null ? request.getParameter("name").trim() : "unknown";

        // 初始化session，通过Session传递下去，给Business和Ability进行匹配判断
        sessionManager.initSession(new MyParam(name));
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
        //  清空session
        sessionManager.removeSession();
    }
}


// 注入Interceptor
@Configuration
public class WebInterceptorConfigurer implements WebMvcConfigurer {
    @Resource
    private Interceptor interceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(interceptor).addPathPatterns("/**").excludePathPatterns("/favicon.ico");
    }
}
```

#### 7. 启动SpringBoot
```java
// 需要@ExtensionScan注解，用来扫描ExtensionPoint注解标识的接口
@SpringBootApplication
@ExtensionScan
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

#### 8. 发起请求进行验证
```http
request:   GET http://localhost:8080/api/process?name=a
response:  res: ext1 = businessA doSomething1, ext2 = businessA doSomething2, ext3List = [default doSomething3]

request:   GET http://localhost:8080/api/process?name=b
response:  res: ext1 = businessB doSomething1, ext2 = default doSomething2, ext3List = [businessB doSomething3, default doSomething3]
```

***

下一章: [框架使用教程(复杂demo)](https://github.com/xiaoshicae/easy-extension/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B(%E5%A4%8D%E6%9D%82demo))  &nbsp; 上一章: [框架核心概念](https://github.com/xiaoshicae/easy-extension/wiki/%E6%A1%86%E6%9E%B6%E6%A0%B8%E5%BF%83%E6%A6%82%E5%BF%B5)


