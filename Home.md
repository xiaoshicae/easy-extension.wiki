# 框架简介
Easy-Extension框架主要解决`复杂系统的扩展性问题`，适用于有多接入方，且不同接入方有定制化的扩展诉求场景。例如电商交易，履约等中台系统。

## ✨ v3新特性
* **注解**: 支持通过注解的方式注册Ability和Business，简洁灵活。
* **Scope**: 支持一次请求命中多个业务的场景。
* **管理后台**: 提供可视化的管理后台能力，方便查看系统扩展点，能力，业务接入情况，同时提供了扩展点冲突检测等功能。

## 🖇️ 架构
<img src="https://github.com/xiaoshicae/easy-extension-sample/blob/3ddc50b0115747fe707b679916b7b48e06f96e90/doc/global-arc.png">

## ⭐️ easy-extension接入

```xml
<dependency>
    <groupId>io.github.xiaoshicae</groupId>
    <artifactId>easy-extension-spring-boot-starter</artifactId>
    <version>3.1.1</version>
</dependency>
```
## 🔖 springboot项目yml配置
```yaml
easy-extension:
  # 允许未知业务，默认false
  # true: 未匹配到任何业务时，走默认兜底能力的实现 (适用于平台功能体验不不需要事先提供业务身份)
  # false: 匹配唯一的业务身份，未匹配或匹配多个，均会抛出异常
  # 为了提高系统健壮性，建议设为false，明确每次请求的业务身份
  allow-unknown-business: true
  # 是否开启日志打印
  # true: 打印业务和能力注册情况，打印每次请求匹配的业务和能力情况
  enable-log: true
  # 管理后台 admin
  admin:
    # 系统文档访问地址，如果设置会体现在管理后台的右上角
    docUrl: "https://github.com/xiaoshicae/easy-extension"
    # 管理后台 访问地址，默认/easy-extension-admin
    path: /easy-extension-admin
             
```

## Admin 在线体验
* 在线体验地址: https://www.xlemon.site/easy-extension-admin


## 📖 文档模块简介
* [扩展点](https://github.com/xiaoshicae/easy-extension/wiki/%E6%89%A9%E5%B1%95%E7%82%B9): 介绍扩展点及默认实现。
* [能力](https://github.com/xiaoshicae/easy-extension/wiki/%E8%83%BD%E5%8A%9B): 介绍能力定义。
* [业务](https://github.com/xiaoshicae/easy-extension/wiki/%E4%B8%9A%E5%8A%A1): 介绍业务定义。
* [Session](https://github.com/xiaoshicae/easy-extension/wiki/Session): 介绍session，分析一次完整请求处理流程。
* [扩展点注入](https://github.com/xiaoshicae/easy-extension/wiki/%E6%89%A9%E5%B1%95%E7%82%B9%E6%B3%A8%E5%85%A5): 介绍如何注入扩展点及使用。
* [冲突解决策略](https://github.com/xiaoshicae/easy-extension/wiki/%E5%86%B2%E7%AA%81%E8%A7%A3%E5%86%B3%E7%AD%96%E7%95%A5): 介绍扩展点冲突，以及冲突解决策略。
* [样例分析](https://github.com/xiaoshicae/easy-extension/wiki/%E6%A0%B7%E4%BE%8B%E5%88%86%E6%9E%90): 以一个完整的样例进行分析，介绍框架如何使用。
* [管理后台](https://github.com/xiaoshicae/easy-extension/wiki/%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0): 介绍管理后台的启用，以及提供的能力情况。
* [其它](https://github.com/xiaoshicae/easy-extension/wiki/%E5%85%B6%E5%AE%83): 讨论下系统设计及可能的迭代方向。


***

* 下一章:  [扩展点](https://github.com/xiaoshicae/easy-extension/wiki/%E6%89%A9%E5%B1%95%E7%82%B9)