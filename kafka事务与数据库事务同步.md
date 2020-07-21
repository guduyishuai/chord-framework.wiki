# 快速开始
请参看上一章的《kafka精确一次性语义》的快速开始部分

# 配置
目前与数据库事务的同步必须在精确一次性语义下进行   
请参看上一章的《kafka精确一次性语义》的配置部分   

# 使用方法
只要工程中存在DataSourceTransactionManager类型的bean，则会自动同步该事务   
发送时使用事务
``` java
template.executeInTransaction(t ->
   t.send("topic1", "testA")
);
```
接收时还可以再发送一个消息给其他主题，这个时候的发送也被事务管理
```java
@KafkaListener(id = "group1", topics = "topic1")
public void listen1(String in) {
   // 如果抛出异常，消息发送不出去
   // 当异常不存在时，会精确发送一条记录，不会多发送和丢失
   // 该消息发送因为被事务管理，所以不必写到最后
   this.kafkaTemplate.send("topic2", in.toUpperCase());

   // 如果抛出异常，数据库回滚
   // 当异常不存在时，会精确插入一条记录，不会重复插入和丢失
   this.jdbcTemplate.execute("insert into mytable (data) values ('" + in + "')");
}

@KafkaListener(id = "group2", topics = "topic2")
public void listen2(String in) {
   System.out.println("-----------------------" + in);
}
```
