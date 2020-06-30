# 快速开始
引入starter
``` xml
 <dependency>
    <groupId>com.chord.framework</groupId>
    <artifactId>chord-framework-mutex-lock-starter</artifactId>
    <version>${chord.framework.version}</version>
 </dependency>
```
引入redis
``` xml
 <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
 </dependency>
```
spring-boot的自身依赖省略，比如：
``` xml
<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter</artifactId>
</dependency>
```
## 使用jedis
如果要使用jedis作为底层的redis客户端，需要引入jedis的依赖
``` xml
<dependency>
   <groupId>redis.clients</groupId>
   <artifactId>jedis</artifactId>
</dependency>
```

## 使用lettuce
默认使用lettuce，不需要做任何处理

# 配置
配置分为jedis和lettuce
## 使用jedis
在application.yml中进行配置
``` yaml
chord:
  mutex:
    lock:
      redis:
        lockKey: lock # 锁存储的键值，默认是chord_lock
        lockExpireTime: 10 # 锁超时时间，默认是6s
        connection:
          url: redis://127.0.0.1:6379 # 连接地址
          jedis: # jedis配置
            pool: # 连接池配置
              maxIdle: 10 # 最大空闲连接数
```
示例里面只做了最简单的配置，其实`chord.mutex.lock.redis.connection`以下的配置和`spring-boot`的redis配置完全一致，支持单机，哨兵，集群配置   
可以参看`RedisProperties`类，或者查看`spring-boot`的官方文档
## 使用lettuce
``` yaml
chord:
  mutex:
    lock:
      redis:
        lockKey: lock # 锁存储的键值，默认是chord_lock
        lockExpireTime: 10 # 锁超时时间，默认是6s
        connection:
          url: redis://127.0.0.1:6379 # 连接地址
          lettuce: # lettuce配置
            pool: # 连接池配置
              maxIdle: 10 # 最大空闲连接数
```
示例里面只做了最简单的配置，其实`chord.mutex.lock.redis.connection`以下的配置和`spring-boot`的redis配置完全一致，支持单机，哨兵，集群配置   
可以参看`RedisProperties`类，或者查看`spring-boot`的官方文档

## 自定义锁存储的值
默认锁存储的值为UUID，可以通过实现`LockValueGenerator`进行自定义
``` java
 public interface LockValueGenerator {

    /**
     *
     * 生成锁对应的值，比如redis的value
     *
     * @return
     */
    Serializable generate();

 }
```
然后将自己实现的`LockValueGenerator`注册成bean

# 编码
注入`RedisLockFactory`，通过`RedisLockFactory`获得分布式锁`Lock`对象   
然后通过`Lock`进行锁获取和锁释放  
示例如下：
``` java

@Autowired
private RedisLockFactory redisLockFactory;

public void test() {
   try {
     // 获得分布式锁对象
     Lock lock = RedisLockFactory .create("test");
     // 获得锁
     if (!lock.acquire(time, unit) ) {
         throw new IllegalStateException("could not acquire the lock");
     }
     try {
          // do something here
     } catch (Exception e) {
         e.printStackTrace();
     } finally {
         // 释放锁
         lock.release();
     }
   } catch ( Exception e ) {
       e.printStackTrace();
   } finally {
       // 清空资源
       CloseableUtils.closeQuietly(client);
       zookeeeperLockFactoryWrapper.close();
   }
}

```