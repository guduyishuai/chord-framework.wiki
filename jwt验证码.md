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
在配置中设置redis
``` yaml
chord:
  security:
    captcha:
      connection:
        url: redis://127.0.0.1:6379
```
从chord.security.captcha.connection开始的设置通spring的redis设置，支持单点，哨兵，集群   
这里的redis设置时独立的，项目本身可以使用其他的redis
``` yaml
spring:
  redis:
    url: redis://192.168.21.104:6379
```
如果要使用同一个redis，只需要配置相同即可，可以使用占位符的方式比如${spring.redis.url}   
注意：@EnableCaptcha和redis配置如果缺少任何一项，验证码验证都将关闭

## 身份认证时传验证码参数
身份认证的时候需要传递验证码参数，可以通过captchaCode参数。其他参数请参看上一章节`jwt快速搭建`的`生成token`部分

## 生成验证码
验证码的生成需要用户自己实现，redis中的key为chord_captcha_ + ip，ip的获取请使用IpResolver的getIp方法