# 说明
框架如果使用精确一致性语义，只需要将@EnableKafka的模式设置为EOS，默认为EOS   
如果不使用精确一致性语义，则设置为@EnableKafka(mode = EnableKafka.Mode.NORMAL)   

# 生产者参数
框架提供了一些调整后的默认kafka参数，列举如下
- batch.size：默认为16KB，调整为了32KB，该值的提高有利于吞吐量，需要结合bufferMemory考虑，bufferMemory需要通过压测确定
- compression.type：默认不使用压缩，调整为使用LZ4压缩
- acks：默认为1，表示只需要leader写了日志后则返回成功，不需要等follower同步   
        如果leader写了日志后马上宕机，新选举的leader将没有刚发送的消息，造成消息丢失   
        调整为all，表示需要leader写日志，并且ISR中的所有follower同步了日志，才返回成功

# 消费者参数
- max.poll.records：默认为500，表示每次poll获取最大的消息数，这里调整为1000
- partition.assignment.strategy：默认为RangeAssignor，调整为StickyAssignor
- enable.auto.commit：默认是true，调整为false
- fetch.min.bytes：只有broker的消息达到了该值才会发送给消费者，消费者从服务器获取的最小字节，当主题不活跃时，可以加大该值，降低broker和消费者的工作负载，默认值1，表示一有消息就发送给消费者   
                   如果数据量不大，消费者CPU很高，可以加大该值   
                   消费者比较多，加大该值，可以降低broker的工作负载   
                   调整为1MB
- auto.offset.reset：默认为lastest，调整为earliest

# 自定义参数
如果要自定义参数进行调优,可以通过以下方式进行配置   
- 直接使用spring-kafka的配置项在yaml中配置   
- 通过继承NormalKafkaProducerFactory实现自己的ProducerFactory，继承NormalKafkaConsumerFactory实现自己的ConsumerFactory，然后注册成bean   

需要注意的是，使用了语义，有些和语义相关的配置不能被覆盖

# 重试与失败处理
默认重试使用指数退避测率，第一次重试延时500ms，然后每次按照1.5倍增加重试间隔时间，重试时间不超过1分钟，超过1分钟则做失败处理   
默认失败处理仅仅记录错误日志   

# 自定义重试与失败处理
自定义重试策略，可以实现BackOff接口   
自定义失败处理可以实现ConsumerRecordRecoverer接口   
如果是精确一次性语义，则需要将实现的BackOff和ConsumerRecordRecoverer，设置到AfterRollbackProcessor中，并注册成bean，举例如下
``` java
@Bean
public AfterRollbackProcessor<Object, Object> afterRollbackProcessor(ObjectProvider<ConsumerRecordRecoverer> consumerRecordRecoverer) {
   ExponentialBackOff exponentialBackOff = new ExponentialBackOff(500L, 1.5);
   exponentialBackOff.setMaxElapsedTime(60000);
   return new DefaultAfterRollbackProcessor(consumerRecordRecoverer.getIfAvailable(
       ()-> (record, ex) -> logger.error("Failed to process " + record, ex)
   ), exponentialBackOff);
}
```
如果是普通模式，则需要将实现的BackOff和ConsumerRecordRecoverer，设置到ErrorHandler中，并注册成bean，举例如下
``` java
@Bean
public ErrorHandler errorHandler(ObjectProvider<ConsumerRecordRecoverer> consumerRecordRecoverer) {
   ExponentialBackOff exponentialBackOff = new ExponentialBackOff(500L, 1.5);
   exponentialBackOff.setMaxElapsedTime(60000);
   return new SeekToCurrentErrorHandler(consumerRecordRecoverer.getIfAvailable(
        ()-> (record, ex) -> logger.error("Failed to process " + record, ex)
   ), exponentialBackOff);
}
```