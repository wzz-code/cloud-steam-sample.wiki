在项目中开始使用spring-cloud-stream的推荐方法是使用依赖关系管理系统 - 下面的代码段可以复制并粘贴到您的构建中。需要帮忙？请参阅我们使用 [Maven](https://spring.io/guides/gs/maven/) 和 [Gradle](https://spring.io/guides/gs/gradle/) 构建的入门指南。

#### Maven
```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-stream-dependencies</artifactId>
            <version>Brooklyn.SR3</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-stream</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-stream-kafka</artifactId>
    </dependency>
</dependencies>
```

#### Gradle
```groovy
buildscript {
    dependencies {
        classpath "io.spring.gradle:dependency-management-plugin:0.5.2.RELEASE"
    }
}

apply plugin: "io.spring.dependency-management"

dependencyManagement {
     imports {
          mavenBom 'org.springframework.cloud:spring-cloud-stream-dependencies:Brooklyn.SR3'
     }
}

dependencies {
    compile 'org.springframework.cloud:spring-cloud-stream'
    compile 'org.springframework.boot:spring-boot-starter-kafka'
    compile 'org.springframework.cloud:spring-cloud-starter-stream-kafka'
}
```

只要Spring Cloud Stream和Spring Cloud Stream binder在类路径上，任何带有 `@EnableBinding` 的Spring Boot应用程序都将绑定到总线提供的外部代理（例如 RabbitMQ 或 Kafka，取决于您选择的实现）。示例应用：

转到 http://start.spring.io 并使用 `Stream Kafka` 依赖项创建一个项目。修改主类如下图所示：

```java
@SpringBootApplication
@EnableBinding(Source.class)
public class StreamdemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(StreamdemoApplication.class, args);
    }

    @Bean
    @InboundChannelAdapter(value = Source.OUTPUT)
    public MessageSource<String> timerMessageSource() {
        return () -> new GenericMessage<>(new SimpleDateFormat().format(new Date()));
    }

}
```

运行应用程序时，请确保Kafka正在运行。您可以使用Kafka提供的 `kafka-consloe-consumer.sh` 实用程序来监视在输出主题上发送的消息。
