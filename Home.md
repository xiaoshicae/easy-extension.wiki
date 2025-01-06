# 框架简介
Easy-Extension框架主要解决`复杂系统的扩展性问题`，适用于有多接入方，且不同接入方有定制化的扩展诉求场景。例如电商交易，履约等中台系统。

## ✨ v3.0.1重磅升级
* 注解: 支持Ability 和 Business通过注解方式定义，简洁灵活。
* 管理后台: 提供可视化的管理后台能力，方便查看系统扩展点，能力，业务接入情况，同时提供了扩展点冲突检测等功能。

## 🖇️ 架构
![](/doc/global-arc.svg)

## ⭐️ easy-extension接入

```xml
<dependency>
    <groupId>io.github.xiaoshicae</groupId>
    <artifactId>easy-extension-spring-boot-starter</artifactId>
    <version>3.0.1</version>
</dependency>
```

## 📖 文档模块简介
* **扩展点**: 介绍扩展点及默认实现。
* **能力**: 介绍能力定义。
* **业务**: 介绍业务定义。
* **session**: 介绍session，分析一次完整请求处理流程。
* **冲突策略**: 介绍扩展点冲突，以及冲突解决策略。
* **使用样例**: 以一个完整的样例进行分析，介绍框架如何使用。
* **依赖注入**: 介绍如何注入扩展点。
* **管理后台**: 介绍管理后台的启用，以及提供的能力情况。
* **其它**: 讨论下系统设计及可能的迭代方向。


***


* 下一章:  [扩展点](https://github.com/xiaoshicae/easy-extension/wiki/%E6%A1%86%E6%9E%B6%E6%A0%B8%E5%BF%83%E6%A6%82%E5%BF%B5)