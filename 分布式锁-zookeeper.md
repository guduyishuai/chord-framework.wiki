# 快速开始
引入starter
``` xml
 <dependency>
    <groupId>com.chord.framework</groupId>
    <artifactId>chord-framework-mutex-lock-starter</artifactId>
 </dependency>
```
引入zookeeper
这里支持的zookeeper为3.4.x，由于其本身与spring-boot的日志冲突，以及curator对3.4.x支持的冲突，需要如下配置
``` xml
<dependency>
 <groupId>org.apache.zookeeper</groupId>
 <artifactId>zookeeper</artifactId>
 <exclusions>
    <exclusion>
       <artifactId>slf4j-log4j12</artifactId>
       <groupId>org.slf4j</groupId>
    </exclusion>
    <exclusion>
       <artifactId>log4j</artifactId>
       <groupId>log4j</groupId>
    </exclusion>
 </exclusions>
</dependency>

<dependency>
    <groupId>org.apache.curator</groupId>
    <artifactId>curator-recipes</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.apache.zookeeper</groupId>
            <artifactId>zookeeper</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<dependency>
    <groupId>org.apache.curator</groupId>
    <artifactId>curator-framework</artifactId>
</dependency>
```
spring-boot的自身依赖省略，比如：
``` xml
<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter</artifactId>
</dependency>
```

# 配置
在application.yml中进行配置
``` yaml
chord:
  mutex:
    lock:
      zookeeper:
        connectString: 127.0.0.1:2181 # zookeeper连接地址
        lockPath: /examples/locks # 锁节点
```
其余配置项   
* sessionTimeoutMs：session超时时间，默认60000nm
* connectionTimeoutMs：连接超时时间，默认15000nm

# 编码
注入`ZookeeeperLockFactoryWrapper`，通过`ZookeeeperLockFactoryWrapper`获得分布式锁`Lock`对象   
由于使用zookeeper，需要通过`ZookeeeperLockFactoryWrapper`获得`CuratorFramework`   
最后要记得关闭`CuratorFramework`和`ZookeeeperLockFactoryWrapper`   
示例如下：
``` java

@Autowired
private ZookeeeperLockFactoryWrapper zookeeeperLockFactoryWrapper;

public void test() {
   // 获得zookeeper的CuratorFramework
   CuratorFramework client = zookeeeperLockFactoryWrapper.getCuratorFramework();
   try {
     // 链接zookeeper
     client.start();
     // 获得分布式锁对象
     Lock lock = zookeeeperLockFactoryWrapper.create("test");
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