# 快速开始
引入starter
``` xml
 <dependency>
    <groupId>com.chord.framework</groupId>
    <artifactId>chord-framework-mutex-lock-starter</artifactId>
 </dependency>
```
引入redission
``` xml
 <dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson-spring-boot-starter</artifactId>
 </dependency>
```

# 配置
在application.yml中进行配置
``` yaml
chord:
  mutex:
    lock:
      redission:
        config: "classpath:redission_lock.yml" # redission的具体配置
```
例子中的redission_lock.yml配置和redission的配置完全一样   
可以参考redission官方文档获取更多的信息https://github.com/redisson/redisson/wiki/2.-Configuration   
举例如下
``` yaml
singleServerConfig:
  idleConnectionTimeout: 8
  connectTimeout: 10000
  timeout: 3000
  retryAttempts: 3
  retryInterval: 1500
  password: null
  subscriptionsPerConnection: 5
  clientName: null
  address: "redis://127.0.0.1:6379"
  subscriptionConnectionMinimumIdleSize: 1
  subscriptionConnectionPoolSize: 50
  connectionMinimumIdleSize: 24
  connectionPoolSize: 64
  database: 0
  dnsMonitoringInterval: 5000
threads: 16
nettyThreads: 32
transportMode: "NIO"
```

# 编码
注入`ZookeeeperLockFactoryWrapper`，通过`ZookeeeperLockFactoryWrapper`获得分布式锁`Lock`对象   
由于使用zookeeper，需要通过`ZookeeeperLockFactoryWrapper`获得`CuratorFramework`   
最后要记得关闭`CuratorFramework`和`ZookeeeperLockFactoryWrapper`   
示例如下：
``` java

@Autowired
private RedissionLockFactory redissionLockFactory;

public void test() {
   try {
     // 获得分布式锁对象
     Lock lock = redissionLockFactory.create("test");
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
   }
}

```