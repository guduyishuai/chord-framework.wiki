# 功能特性
- Sentinel网关相关配置信息通过nacos进行持久化
- 与nacos联动，双方均可修改配置，并进行联动
- 解决事务问题，nacos和sentinel有一方同步失败，则全部失败，不会造成数据不一致的问题
- 提供yml配置的方式配置api组，并且将规则同步到sentinel与nacos

# 快速开始
引入starter
``` xml
   <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-gateway</artifactId>
   </dependency>

   <dependency>
      <groupId>com.chord.framework</groupId>
      <artifactId>chord-framework-sentinel-gateway-adapter-starter</artifactId>
      <version>${chord.framework.version}</version>
   </dependency>

   <dependency>
      <groupId>com.chord.framework</groupId>
      <artifactId>chord-framework-sentinel-starter</artifactId>
      <version>${chord.framework.version}</version>
   </dependency>
```

# 配置
通过配置，使支持的功能起效果
## nacos同步配置
这里提供一个配置的示例，用户可以根据实际情况自己修改
``` yaml
spring:
  cloud:
    sentinel:
      transport:
        dashboard: "127.0.0.1:8846" # sentinel服务
      datasource:
        gateway-flow: # 网关限流(可以随便指定名称)
          nacos:
            server-addr: 127.0.0.1:8848 # nacos服务
            dataId: ${spring.application.name}-sentinel-${spring.cloud.sentinel.datasource.gateway-flow.nacos.rule-type} # nacos作为配置中心的dataId，这里的思路是每个服务的一个配置项对应一个dataId，比如网关限流
            groupId: ${spring.profiles.active} # nacos的dataId下面的groupId，这里的思路是使用环境作为groupId
            rule-type: gw-flow # 配置类型
        gateway-api: # 网关api组限流(可以随便指定名称)
          nacos:
            server-addr: ${spring.cloud.sentinel.datasource.gateway-flow.nacos.server-addr}
            dataId: ${spring.application.name}-sentinel-${spring.cloud.sentinel.datasource.gateway-api.nacos.rule-type}
            groupId: ${spring.profiles.active}
            rule-type: gw-api-group
      eager: true # 启动时sentinel控制面板就能识别该应用
```
## yaml配置api组
这里同样提供一个示例
``` yaml
chord:
  sentinel:
    gateway:
      api:
        enable-nacos: true # 是否同步nacos
        definition: # 定义api组
          hello: # api组名(可以随便指定名称)
            item: # api组成员
              - pattern: /test/** # api匹配规则，可以使用ant风格
                stategy: PREFIX # 匹配策略，支持的有EXACT，PREFIX，REGEX，CONTAINS
```
如上配置，凡是test开始的请求会被作为一组api进行限流   
策略支持的有
- EXACT：只有与pattern完全相等的请求被认为是api组的成员
- PREFIX：和pattern前缀匹配的请求被认为是api组的成员
- REGEX：和pattern正则表达式匹配的请求被认为是api组的成员
- CONTAINS：包含pattern的请求被认为是api组的成员