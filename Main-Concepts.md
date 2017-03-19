## 主要概念

Spring Cloud Stream提供了一些简化写消息驱动微服务应用程序的抽象和原语。本节概述以下内容：

+ Spring Cloud Stream的应用程序模型
+ 抽象绑定
+ 持久发布 - 订阅支持
+ 消费者群体支持
+ 分区支持
+ 可挺拔API绑定

### 应用程序模型

Spring Cloud Stream应用程序由一个中间件中立的核心组成。应用程序通过由Spring Cloud Stream注入的输入和输出通道与外部世界通信。通道通过中间件特定的绑定器实现连接到外部代理。

如图，Spring Cloud Stream应用程序

![](http://docs.spring.io/spring-cloud-stream/docs/Brooklyn.SR3/reference/htmlsingle/images/SCSt-with-binder.png.pagespeed.ce.0I9JWV97tp.png)

#### Fat JAR

Spring Cloud Stream应用程序可以在IDE中以独立模式运行测试。要在生产环境中运行Spring Cloud Stream应用程序，可以使用Maven或Gradle提供的标准Spring Boot工具来创建可执行（或 “fat”）JAR。

