# 简单场景Demo演示(业务叠加能力)
* 完整demo代码可以参考: [easy-extension-sample](https://github.com/xiaoshicae/easy-extension-sample) 项目中的复杂样例Demo [spring-boot-sample-complex](https://github.com/xiaoshicae/easy-extension-sample/tree/master/spring-boot-sample-complex)

# 以电商的下单场景为例
### 1. 系统扩展点 & 业务 & 能力  
<img src="https://github.com/xiaoshicae/easy-extension-sample/blob/master/doc/sample-complex-1.png?raw=true"  width="600" />

# 样例实现效果(代码示意)
```java
@RestController
@RequestMapping("/api")
public class CreateOrderController {

    // 超时未支付自动关单扩展点
    @ExtensionInject
    private AutoCloseOrderTimeExt autoCloseOrderTimeExt;

    // 构建订单tag扩展点(匹配到的business和ability均会执行)
    @ExtensionInject
    private List<BuildOrderTagExt> buildOrderTagExtList;

    // 跳过发送消息扩展点
    @ExtensionInject
    private SkipSendMsgExt skipSendMsgExt;

    @GetMapping("/create_order")
    public OrderDTO CreateOrder(
            @RequestParam("category") String category,
            @RequestParam(value = "secondCategory", required = false) String secondCategory,
            @RequestParam(value = "extra", required = false) String extra
    ) throws Exception {

        // 根据扩展点计算自动关单时间
        Duration duration = autoCloseOrderTimeExt.autoCloseOrderTime();

        // 根据扩展点构建订单tag
        List<OrderTagDTO> orderTagList = new ArrayList<>();
        for (BuildOrderTagExt buildOrderTagExt : buildOrderTagExtList) {
            List<OrderTagDTO> tags = buildOrderTagExt.buildOrderTagExt();
            orderTagList.addAll(tags);
        }

        // 构建订单
        OrderDTO order = OrderDTO.
                builder().
                orderId("123").
                userId("abc").
                category(category).
                secondCategory(secondCategory).
                extra(extra).
                autoCloseSeconds(duration.toSeconds()).
                orderTagList(orderTagList).
                build();

        // 是否发送订单创建消息
        if (!skipSendMsgExt.skipSendMsg()) {
            System.out.println("send create order message ...");
        }

        return order;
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
        <version>2.0.0</version>
    </dependency>
</dependencies>
```

#### 2. 定义系统扩展点
```java
// 超时支付，自动关单时间扩展点
@ExtensionPoint
public interface AutoCloseOrderTimeExt {
    Duration autoCloseOrderTime();
}

// 构建订单标签扩展点
@ExtensionPoint
public interface BuildOrderTagExt {
    List<OrderTagDTO> buildOrderTagExt();
}

// 跳过发送消息扩展点
@ExtensionPoint
public interface SkipSendMsgExt {
    boolean skipSendMsg();
}
```

#### 3. 定义用于业务身份和能力匹配的参数
```java
// 用于业务或者能力匹配的参数，通过Session传递给Business和Ability进行匹配判断
@Data
@AllArgsConstructor
public class ParamDTO {
    private final String category;
    private final String secondCategory;
    private final String extra;
}
```

#### 4. 为系统提供Default能力实现
```java
// 默认能力，在所有扩展点都没命中的情况下，会走系统提供的默认扩展点实现
@Component
public class DefaultAbility extends BaseDefaultAbility<ParamDTO> implements AutoCloseOrderTimeExt, BuildOrderTagExt, SkipSendMsgExt {

    @Override
    public Duration autoCloseOrderTime() {
        return Duration.ofMinutes(5);
    }

    @Override
    public List<OrderTagDTO> buildOrderTagExt() {
        return List.of();
    }

    @Override
    public boolean skipSendMsg() {
        return false;
    }
}
```

#### 5. 能力定义
```java
// 免费试能力
@Component
public class FreeTrialAbility extends AbstractAbility<ParamDTO> implements AutoCloseOrderTimeExt, BuildOrderTagExt, SkipSendMsgExt {
    // 能力code
    public static final String abilityCode = "ecom.ability.free";

    @Override
    public String code() {
        return abilityCode;
    }

    // secondCategory == "free" 会匹配到该能力
    @Override
    public Boolean match(ParamDTO productInfo) {
        return productInfo.getSecondCategory().equals("free") || productInfo.getExtra().equals("lemon");
    }

    // 能力的扩展点实现
    @Override
    public List<OrderTagDTO> buildOrderTagExt() {
        return List.of(new OrderTagDTO("is_free_trail", "true"));
    }

    // 能力的扩展点实现
    @Override
    public boolean skipSendMsg() {
        return true;
    }

    // 能力的扩展点实现
    @Override
    public Duration autoCloseOrderTime() {
        return Duration.ofDays(30);
    }
}


// 预售能力
@Component
public class PreSaleAbility extends AbstractAbility<ParamDTO> implements BuildOrderTagExt {
    // 能力code
    public static final String abilityCode = "ecom.ability.presale";

    @Override
    public String code() {
        return abilityCode;
    }

    // secondCategory == "presale" 会匹配到该能力
    @Override
    public Boolean match(ParamDTO productInfo) {
        return productInfo.getSecondCategory().equals("presale");
    }

    // 能力的扩展点实现
    @Override
    public List<OrderTagDTO> buildOrderTagExt() {
        return List.of(new OrderTagDTO("is_presale", "true"));
    }
}
```

#### 6. 不同业务方对接口的实现
```java
// 外卖业务
@Component
public class BusinessDeliver extends AbstractBusiness<ParamDTO> implements AutoCloseOrderTimeExt, BuildOrderTagExt {
    // 业务身份code
    private static final String businessCode = "ecom.deliver.deliver";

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

    // category == "deliver" 会匹配到该业务身份
    @Override
    public Boolean match(ParamDTO productInfo) {
        return productInfo.getCategory().equals("deliver");
    }

    // 挂载了预售能力和免费试能力 (业务优先级和多个能力的优先级，会一起排序，数值越小，优先级越高)
    @Override
    public List<UsedAbility> usedAbilities() {
        return List.of(new UsedAbility(PreSaleAbility.abilityCode, 10), new UsedAbility(FreeTrialAbility.abilityCode, 20));
    }

    // 业务自定义扩展点实现
    public Duration autoCloseOrderTime() {
        return Duration.ofMinutes(20);
    }

    // 业务自定义扩展点实现
    @Override
    public List<OrderTagDTO> buildOrderTagExt() {
        return Arrays.asList(new OrderTagDTO("order_type", "deliver"));
    }
}

// 电影票业务
@Component
public class BusinessFilm extends AbstractBusiness<ParamDTO> implements AutoCloseOrderTimeExt {
    // 业务身份code
    private static final String businessCode = "ecom.groupon.film";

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

    // category == "film" 会匹配到该业务身份
    @Override
    public Boolean match(ParamDTO productInfo) {
        return productInfo.getCategory().equals("film");
    }

    // 挂载了预售能力
    @Override
    public List<UsedAbility> usedAbilities() {
        return List.of(new UsedAbility(PreSaleAbility.abilityCode, 200));
    }

    // 业务自定义扩展点实现
    @Override
    public Duration autoCloseOrderTime() {
        return Duration.ofMinutes(10);
    }
}
```


#### 7. interceptor定义(每次请求都需要识别业务身份)
* 定义拦截器
```java

@Component
public class BusinessInterceptor implements HandlerInterceptor {

    @Resource
    private ISessionManager<ParamDTO> sessionManager;


    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 根据入参构造用于business和ability匹配的参数
        String category = StringUtils.defaultString(request.getParameter("category"));
        String secondCategory = StringUtils.defaultString(request.getParameter("secondCategory"));
        String extra = StringUtils.defaultString(request.getParameter("extra"));

        // 初始化session
        sessionManager.initSession(new ParamDTO(category, secondCategory, extra));
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
        //  清空session
        sessionManager.removeSession();
    }
}

@Configuration
public class WebInterceptorConfigurer implements WebMvcConfigurer {

    private BusinessInterceptor interceptor;

    @Autowired
    public void setInterceptor(BusinessInterceptor interceptor) {
        this.interceptor = interceptor;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(interceptor).addPathPatterns("/**").excludePathPatterns("/favicon.ico");
    }
}
```

#### 8. 启动SpringBoot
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

#### 9. 发起请求进行验证
* 只考虑命中业务，未命中能力情况
```json
// 只命中外卖业务
// request:   GET http://localhost:8080/api/create_order?category=deliver
// response:
{
  "orderId": "123",
  "userId": "abc",
  "category": "deliver",
  "secondCategory": null,
  "extra": null,
  "autoCloseSeconds": 1200,
  "orderTagList": [
    {
      "name": "order_type",
      "value": "deliver"
    }
  ]
}

// 只命中电影票业务
// request:   GET http://localhost:8080/api/create_order?category=film
// response:
{
  "orderId": "123",
  "userId": "abc",
  "category": "film",
  "secondCategory": null,
  "extra": null,
  "autoCloseSeconds": 600,
  "orderTagList": [
    
  ]
}

// 未命中任何业务
// request:   GET http://localhost:8080/api/create_order?category=unknown
// response:
{
  "orderId": "123",
  "userId": "abc",
  "category": "unknown",
  "secondCategory": null,
  "extra": null,
  "autoCloseSeconds": 300,
  "orderTagList": [
    
  ]
}
```

* 同时命中业务和能力的情况
```json
// 命中外卖和外卖挂载的所有能力
// request:   GET http://localhost:8080/api/create_order?category=deliver&secondCategory=presale&extra=lemon
// response:
{
  "orderId": "123",
  "userId": "abc",
  "category": "deliver",
  "secondCategory": "presale",
  "extra": "lemon",
  "autoCloseSeconds": 2592000,
  "orderTagList": [
    {
      "name": "is_presale",
      "value": "true"
    },
    {
      "name": "is_free_trail",
      "value": "true"
    },
    {
      "name": "order_type",
      "value": "deliver"
    }
  ]
}

// 命中外卖和外卖挂载的预售能力
// request:   GET http://localhost:8080/api/create_order?category=film&secondCategory=presale
// response:
{
  "orderId": "123",
  "userId": "abc",
  "category": "film",
  "secondCategory": "presale",
  "extra": null,
  "autoCloseSeconds": 600,
  "orderTagList": [
    {
      "name": "is_presale",
      "value": "true"
    }
  ]
}
```

### 10. 业务和能力扩展点实现命中情况分析
<img src="https://github.com/xiaoshicae/easy-extension-sample/blob/master/doc/sample-complex-2.png?raw=true"  width="600" />


***

下一章: [框架使用教程(复杂demo)](https://github.com/xiaoshicae/easy-extension/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B(%E5%A4%8D%E6%9D%82demo))  &nbsp; 上一章: [框架核心概念](https://github.com/xiaoshicae/easy-extension/wiki/%E6%A1%86%E6%9E%B6%E6%A0%B8%E5%BF%83%E6%A6%82%E5%BF%B5)


