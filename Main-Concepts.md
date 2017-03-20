Spring Cloud Stream提供了一些简化写消息驱动微服务应用程序的抽象和原语。本节概述以下内容：

+ Spring Cloud Stream的应用程序模型
+ 抽象绑定
+ 持久发布 - 订阅支持
+ 消费者群体支持
+ 分区支持
+ 可挺拔API绑定

### 2.1 应用程序模型

Spring Cloud Stream应用程序由一个中间件中立的核心组成。应用程序通过由Spring Cloud Stream注入的输入和输出通道与外部世界通信。通道通过中间件特定的绑定器实现连接到外部代理。

如图，Spring Cloud Stream应用程序

![](http://docs.spring.io/spring-cloud-stream/docs/Brooklyn.SR3/reference/htmlsingle/images/SCSt-with-binder.png.pagespeed.ce.0I9JWV97tp.png)

#### 2.1.1 Fat JAR

Spring Cloud Stream应用程序可以在IDE中以独立模式运行测试。要在生产环境中运行Spring Cloud Stream应用程序，可以使用Maven或Gradle提供的标准Spring Boot工具来创建可执行（或 “fat”）JAR。

### 2.2 抽象绑定

Spring Cloud Stream为 `Kafka` 和 `RabbitMQ` 提供了绑定的实现。Spring Cloud Stream还包括一个 [TestSupportBinder](https://github.com/spring-cloud/spring-cloud-stream/blob/master/spring-cloud-stream-test-support/src/main/java/org/springframework/cloud/stream/test/binder/TestSupportBinder.java)，它使一个通道保持未修改，以便测试可以与通道直接而可靠地断言接收到的内容。你可以使用可扩展的API来编写自己的绑定器。

Spring Cloud Stream使用Spring Boot进行配置，Binder抽象使Spring Cloud Stream应用程序能够灵活地连接到中间件。例如，部署者可以在运行时动态地选择通道连接到的目的地（例如，Kafka主题或RabbitMQ交换）。

这种配置可以通过外部配置属性和Spring Boot支持的任何形式（包括应用程序参数，环境变量和 application.yml 或 application.properties 文件）提供。在之前的描述 [Introducing Spring Cloud Stream](Introducing-Spring-Cloud-Stream) 中，设置应用程序属性 `spring.cloud.stream.bindings.input.destination` 设置为 'raw-sensor-data'值，将导致其从原始 `raw-sensor-data` Kafka主题或从绑定到 `raw-sensor-data` RabbitMQ交换的队列读取。

Spring Cloud Stream自动检测和使用classpath上找到的绑定。你可以使用相同的代码轻松使用不同类型的中间件：只需在构建时包含不同的绑定。对于更复杂的用例，您还可以使用应用程序打包多个绑定器，并选择绑定器，甚至是在运行时是否为不同的通道使用不同的绑定器。

### 2.3 持久发布 - 订阅支持

应用程序之间的通信遵循发布 - 订阅模型，其中通过共享主题来广播数据。这可以在下图中看到，其中显示了一组交互式Spring Cloud Stream应用程序的典型部署。

##### 如图，Spring Cloud Stream 发布 - 订阅

![](http://docs.spring.io/spring-cloud-stream/docs/Brooklyn.SR3/reference/htmlsingle/images/SCSt-sensors.png.pagespeed.ce.XJysRlZ_Mq.png)

由传感器报告给HTTP端点的数据被发送到名为 `raw-sensor-data` 的公共目的地。从目的地，它由计算时间窗口平均值的微服务应用程序和由将原始数据摄入HDFS的另一个微服务应用程序独立处理。为了处理数据，两个应用程序都将该主题声明为运行时的输入。

发布 - 订阅通信模型降低了生产者和消费者的复杂性，并且允许将新应用添加到拓扑中而不中断现有流程。例如，在平均值计算应用程序的下游，您可以添加一个计算显示的监视的最高温度值的应用程序。然后，您可以添加另一个应用程序，解释相同的平均值流量以进行故障检测。通过共享主题而不是点对点队列进行所有通信，减少了微服务之间的耦合。

虽然发布 - 订阅消息传递的概念不是新的，但Spring Cloud Stream采取了额外的步骤，使其成为其应用程序模型的明智选择。

### 2.4 消费者群体

虽然发布 - 订阅模型使通过共享主题连接应用程序变得容易，但是通过创建给定应用程序的多个实例来扩展的能力同样重要。当这样做时，应用程序的不同实例被旋转在竞争消费者关系中，其中只有一个实例期望处理给定消息。

Spring Cloud Stream通过消费者组的概念来建模这种行为。（Spring Cloud Stream消息者组与Kafka消费者组类似，并受其启发）。每个用户绑定都可以使用 `spring.cloud.stream.bindings.<channelName>.group` 属性来指定组名。对于下图所示的消费者，此属性将设置为 `spring.cloud.stream.bindings.<channelName>.group=hdfsWrite` 或者 `spring.cloud.stream.bindings.<channelName>.group=average`。

##### 如图，Spring Cloud Stream消费群体

![](http://docs.spring.io/spring-cloud-stream/docs/Brooklyn.SR3/reference/htmlsingle/images/SCSt-groups.png.pagespeed.ce.qJGeeBFK7P.png)

订阅给定目标的所有组都会收到已发布数据的副本，但每个组只有一个成员从该目标接收到给定的消息。默认情况下，当未指定组时，Spring Cloud Stream将应用程序分配给与所有其他使用者组处于发布 - 订阅关系中的匿名且独立的单成员使用者组。

#### 2.4.1 耐用性

与Spring Cloud Stream的应用模型一致，消息费组订阅是耐用的。也就是说，绑定器实现确保组订阅是持久的，并且在创建了组的至少一个订阅，该组将接收消息，即使它们被发送在组中的所有应用程序已停止。

> 匿名订阅是非持久性的。对于一些绑定实现（例如，RabbitMQ），可以具有非持久组订阅。

通常，更好地将应用绑定到给定目的地时总是指定消费者组。当扩展Spring Cloud Stream应用程序时，必须为每个输入绑定指定一个使用者组。这会阻止应用程序的实例接收重复的消息（除非需要这种行为，这是不寻常的）。

### 2.5 分区支持

Spring Cloud Stream提供对给定应用程序的多个实例之间的数据分区的支持。在分区方案中，物理通信介质（例如，代理主题）被视为被构造成多个分区。一个或多个生产者应用程序实例向多个消费者应用程序实例发送数据，并确保由共同特征识别的数据由相同的消费者实例处理。

Spring Cloud Stream提供了一种以统一方式实现分区处理用例的通用抽象。因此，无论代理本身是否被自然分区（例如，Kafka）或不是（例如，RabbitMQ），可以使用分区。

##### 如图，Spring Cloud Stream分区

![](http://docs.spring.io/spring-cloud-stream/docs/Brooklyn.SR3/reference/htmlsingle/images/SCSt-partitioning.png.pagespeed.ce.NeGVYo2JZr.png)

分区是状态处理中的一个关键概念，其中出于性能或一致性原因，确保所有相关数据一起处理是关键的概念。例如，在时间窗口平均计算示例中，重要的是来自任何给定传感器的所有测量由相同的应用实例处理。

> 要设置分区处理场景，必须同时配置数据生成和数据消耗端。
