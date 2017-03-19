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

以下是Sink接口的定义：

```java
public interface Sink {
  String INPUT = "input";

  @Input(Sink.INPUT)
  SubscribableChannel input();
}
```

`@Input`注解标识输入通道，接收到的消息通过该通道进入应用程序；`@Output` 注释标识输出通道，已发布的消息通过该通道离开应用程序。 `@Input` 和 `@Output` 注解可以使用通道名称作为参数；如果未提供名称，则将使用带注解的方法的名称。

Spring Cloud Stream将为您创建一个接口的实现。您可以通过自动接线的应用程序中使用它，如下面的测试用例示例所示。

```java
@RunWith(SpringJUnit4ClassRunner.class)
@SpringApplicationConfiguration(classes = VoteRecordingSinkApplication.class)
@WebAppConfiguration
@DirtiesContext
public class StreamApplicationTests {

  @Autowired
  private Sink sink;

  @Test
  public void contextLoads() {
    assertNotNull(this.sink.input());
  }
}
```
