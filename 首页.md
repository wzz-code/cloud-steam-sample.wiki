欢迎来到 cloud-bus-sample wiki!

本示例是通过阅读Spring官网上的 [ Spring Cloud Stream ](http://cloud.spring.io/spring-cloud-stream/) 版本为 [Brooklyn SR3](http://docs.spring.io/spring-cloud-stream/docs/Brooklyn.SR3/reference/htmlsingle/) 的指南而创建的示例

## Spring Cloud Stream

Spring Cloud Stream 是构建消息驱动的微服务框架。 Spring Cloud Stream 构建在 Spring Boot上，用于创建 DevOps 友好的微服务应用程序和  Spring Integration 以提供与消息代理的连接。Spring Cloud Stream提供一个有意义的消息代理配置，介绍了几个中间件供应商的持久化 pub/sub 语义，消费者组和分区的概念。这个观点配置提供了创建流处理应用程序的基础。

通过向主应用程序添加 `@EnableBinding`注解，您可以立即连接到消息代理，并在方法上添加 `@StreamListener`，您将接收到流处理的事件。

[快速开始](https://github.com/wzz-code/cloud-steam-sample/wiki/Quick-Start)