# 快速开始
引入starter
``` xml
<dependency>
   <groupId>com.chord.framework</groupId>
   <artifactId>chord-framework-security-starter</artifactId>
</dependency>
```
引入spring-redis
``` xml
<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

## 使用jedis
如果使用jedis作为redis客户端，需要引用如下依赖
``` xml
<dependency>
   <groupId>redis.clients</groupId>
   <artifactId>jedis</artifactId>
</dependency>
```

## 使用lettuce
如果使用lettuce作为redis客户端，不需要引用任何其他依赖

# 启用认证服务器
请参看上一章节`jwt快速搭建`的`启用认证服务器`部分

# 配置
## 启用验证码
在启动类上加上@EnableCaptcha注解
``` java
@EnableJwtAuthorizationServer
@EnableCaptcha
@SpringBootApplication
public class AuthorizationServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(AuthorizationServerApplication.class, args);
    }

}
```
在配置中打开启用开关
``` yaml
chord: 
  security: 
    captcha: 
      enable: true
```
