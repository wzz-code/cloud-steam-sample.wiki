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

### 抽象绑定

Spring Cloud Stream为 `Kafka` 和 `RabbitMQ` 提供了绑定的实现。Spring Cloud Stream还包括一个 [TestSupportBinder](https://github.com/spring-cloud/spring-cloud-stream/blob/master/spring-cloud-stream-test-support/src/main/java/org/springframework/cloud/stream/test/binder/TestSupportBinder.java)，它使一个通道保持未修改，以便测试可以与通道直接而可靠地断言接收到的内容。你可以使用可扩展的API来编写自己的绑定器。

Spring Cloud Stream使用Spring Boot进行配置，Binder抽象使Spring Cloud Stream应用程序能够灵活地连接到中间件。例如，部署者可以在运行时动态地选择通道连接到的目的地（例如，Kafka主题或RabbitMQ交换）。

这种配置可以通过外部配置属性和Spring Boot支持的任何形式（包括应用程序参数，环境变量和 application.yml 或 application.properties 文件）提供。在之前的描述 [Introducing Spring Cloud Stream](Introducing-Spring-Cloud-Stream) 中，设置应用程序属性 `spring.cloud.stream.bindings.input.destination` 设置为 'raw-sensor-data'值，将导致其从原始 `raw-sensor-data` Kafka主题或从绑定到 `raw-sensor-data` RabbitMQ交换的队列读取。

Spring Cloud Stream自动检测和使用classpath上找到的绑定。你可以使用相同的代码轻松使用不同类型的中间件：只需在构建时包含不同的绑定。对于更复杂的用例，您还可以使用应用程序打包多个绑定器，并选择绑定器，甚至是在运行时是否为不同的通道使用不同的绑定器。