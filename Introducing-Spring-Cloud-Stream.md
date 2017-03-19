Spring Cloud Stream是构建消息驱动的微服务应用程序的框架。Spring Cloud Stream构建于Spring Boot上，用于创建独立的生产级Spring 应用程序，并使用Spring集成提供与消息代理的连接。它提供来自多个供应商的中间件的观点配置，引入持久性发布 - 订阅语义，消费者组和分区的概念。

您可以向应用程序添加 `@EnableBinding` 注释，以立即连接到消息代理，并且可以向方法添加 `@StreamListener` 以使其接收流处理的事件。以下是一个简单的sink应用程序，它接收外部消息。

```java
@SpringBootApplication
@EnableBinding(Sink.class)
public class VoteRecordingSinkApplication {

  public static void main(String[] args) {
    SpringApplication.run(VoteRecordingSinkApplication.class, args);
  }

  @StreamListener(Sink.INPUT)
  public void processVote(Vote vote) {
      votingService.recordVote(vote);
  }
}
```

`@EnableBinding` 注释使用一个或多个接口作为参数（在这种情况下，参数是单个 `Sink` 接口）。接口声明输入 和/或 输出通道。Spring Cloud Stream提供接口 `Source`，`Sink`，和 `Processor`；你也可以定义自己的接口。
