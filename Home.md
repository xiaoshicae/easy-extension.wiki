# 框架简介
Easy-Extension框架目标是提高复杂系统的扩展性，适用于系统有多个接入方，且不同接入方有定制化的扩展诉求。例如电商交易，履约等中台系统。

# 框架解决的业务场景
![](https://github.com/xiaoshicae/easy-extension/blob/main/doc/target.png?raw=true)


# 更为复杂的场景(业务+能力叠加)
TODO: 业务+能力示意图

# 框架核心概念简述
 1. `业务身份`，业务的唯一标识
 2. `业务`，一组扩展点的实现，业务之间是隔离的，无法复用
 3. `能力`，一组扩展点的实现，能力是可以叠加的，侧重于复用
 4. `冲突解决策略`，当业务叠加一到多个能力时，可能在某个扩展点出现冲突，需要通过一定的策略解决冲突

***


* 下一章:  [框架核心概念](https://github.com/xiaoshicae/easy-extension/wiki/%E6%A1%86%E6%9E%B6%E6%A0%B8%E5%BF%83%E6%A6%82%E5%BF%B5)