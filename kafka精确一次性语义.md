# 快速开始
引入chord的kafka依赖
``` xml
   <dependency>
      <groupId>com.chord.framework</groupId>
      <artifactId>chord-framework-kafka-starter</artifactId>
   </dependency>
```

> 对于broker版本，自己引入了其他的kafka-client版本，这里做一下版本说明   
> 框架使用的是BETA模式的精确一次性语义，broker版本必须是2.5以上才支持   
> broker版本是0.11.0.1以上才支持精确一次性语义   
> 框架使用的kafka-client是2.5，因此必须要broker版本是2.5以上，如果实在想使用2.5以下，0.11.0.1以上的broker，那么请使用kafka-client的2.6以上版本，kafka会自动将模式调整为ALPHA模式

# 配置
主类上使用@EnableKafka注解，注意这里的是com.chord.framework.boot.autoconfigure.kafka.annotation.EnableKafka，不是spring的      
@EnableKafka默认是使用精确一次性语义，如果要禁用这个语义，需要设置@EnableKafka(mode = EnableKafka.Mode.NORMAL)   

由于使用了事务   
必须要加上事务id前缀配置
``` yaml
spring:
  kafka:
    producer:
      transaction-id-prefix: tx- # 事务id前缀
      bootstrap-servers: localhost:9092 # kafka地址
```

# 使用方法
使用方法和spring-kafka一样，注意发送的时候要加上事务
``` java
 template.executeInTransaction(t ->
    t.send("topic1", "test")
 );
```

``` java
@KafkaListener(id = "group1", topics = "topic1")
public void listen(String in) {
   // do something
}
```
