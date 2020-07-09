# 快速开始
引入starter
``` xml
<dependency>
   <groupId>com.chord.framework</groupId>
   <artifactId>chord-framework-security-starter</artifactId>
</dependency>
```

# 认证服务器
## 启用认证服务器
在启动类上加上注解@EnableJwtAuthorizationServer
``` java
@EnableJwtAuthorizationServer
@SpringBootApplication
public class AuthorizationServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(AuthorizationServerApplication.class, args);
    }

}
```
这样简单的配置，已经具备认证服务器的功能。接下来只需要实现自己的用户获取逻辑就可以了

## 身份认证
实现UserDetailsLoader接口，可以在load方法中通过username查询用户信息，将用户信息封装成UserDetails返回即可。系统自动会进行密码判断
``` java
public interface UserDetailsLoader {

   UserDetails load(String username, PasswordEncoder passwordEncoder);

}
```

## 生成token
认证地址为/oauth/token，可以通过chord.security.loginPage和chord.security.loginAccess进行配置，这样做的话需要实现自己的token生成逻辑   
这里用密码模式进行举例，所需的参数如下：   
* client_id：默认是chord，可以自己指定，配置项为chord.security.client.clients[0].clientId
* clientSecret：默认是chord，可以自己指定，配置项为chord.security.client.clients[0].clientSecret
* scope：授权的范围，可以随便填写
* grant_type：password，其他模式和spring-security-oauth2的填写方式相同
* username：用户名
* password：密码   

到此为止，简单的认证服务器功能就介绍完了，下一部分介绍如何进一步的定制化

## 进一步定制化
框架支持spring-security和spring-security-oauth2的所有配置   
具体配置项请看SecurityProperties类   
支持所有的java-config，只有如下两个需要实现特定接口，并注册成bean。
1. 配置client信息从数据库获取，需要设置chord.security.client.inMemory=false。然后实现如下接口，注册成bean
``` java
public interface OAuth2DataSource extends DataSource {

}
```

2. spring-security和spring-security-oauth2支持通过ObjectPostProcessor进行进一步配置，这里需要实现如下接口，注册成bean
``` java
public interface OAuth2ObjectPostProcessor<T> extends ObjectPostProcessor<T> {

}
```

# 资源服务器
## 启用资源服务器
在启动类上加上注解@EnableJwtResourceServer
``` java
@EnableJwtResourceServer
@SpringBootApplication
public class ResourceServerApplication {

   public static void main(String[] args) {
        SpringApplication.run(ResourceServerApplication.class, args);
    }

}
```
这样简单的配置，已经具备资源服务器的功能

## 使用token
获取认证服务器的token后，将token信息填写到Authorization请求头，值为Bearer token