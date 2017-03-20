本节介绍Spring Cloud Stream的编程模型。Spring Cloud Stream提供了许多预定义的注解，用于声明绑定的输入和输出通道以及如何监听通道。

### 3.1 声明和绑定通道

#### 3.1.1 绑定触发通过 `@EnableBinding`

你可以通过将 `@EnableBinding` 注解应用于应用程序的配置类之一，将Spring应用程序转换为Spring Cloud Stream应用程序。`@EnableBinding` 注解本身用 `@Configuration` 进行注解，并触发Spring Cloud Stream基础结构的配置：

```java
...
@Import(...)
@Configuration
@EnableIntegration
public @interface EnableBinding {
    ...
    Class<?>[] value() default {};
}
```

`@EnableBinding` 注解可以作为参数包含一个或多个包含表示 可绑定组件（通常为消息通道）的方法的接口类。

> 在Spring Cloud Stream 1.0中，唯一支持的可绑定组件是Spring Messaging `MessageChannel` 及其扩展 `SubscribableChannel` 和 `PollableChannel` 。未来版本应该使用相同的机制将此支持扩展到其他类型的组件。在本文档中，我们将继续引用渠道。
