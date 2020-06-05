# 功能特性
- 配置信息通过nacos进行持久化
- 与nacos联动，双方均可修改配置，并进行联动
- 解决事务问题，nacos和sentinel有一方同步失败，则全部失败，不会造成数据不一致的问题

# 快速开始
引入starter
``` xml
   <dependency>
      <groupId>com.chord.framework</groupId>
      <artifactId>chord-framework-sentinel-starter</artifactId>
      <version>${chord.framework.version}</version>
   </dependency>
```
# 配置
要使功能起效果，需要在application.yml中做相应的配置，以下是一个示例，可以根据实际情况进行调整
``` yaml
spring:
  cloud:
    sentinel:
      transport:
        dashboard: "127.0.0.1:8846" # sentinel控制面板服务
      datasource:
        flow: # 限流(可以随便指定名称)
          nacos:
            server-addr: 127.0.0.1:8848 # nacos服务
            dataId: ${spring.application.name}-sentinel-${spring.cloud.sentinel.datasource.flow.nacos.rule-type} # nacos作为配置中心的dataId，这里的思路是每个服务的一个配置项对应一个dataId，比如限流
            groupId: ${spring.profiles.active} # nacos的dataId下面的groupId，这里的思路是使用环境作为groupId
            rule-type: flow # 配置类型
        degrade: # 降级(可以随便指定名称)
          nacos:
            server-addr: ${spring.cloud.sentinel.datasource.flow.nacos.server-addr}
            dataId: ${spring.application.name}-sentinel-${spring.cloud.sentinel.datasource.degrade.nacos.rule-type}
            groupId: ${spring.profiles.active}
            rule-type: degrade
        param-flow: # 热点(可以随便指定名称)
          nacos:
            server-addr: ${spring.cloud.sentinel.datasource.flow.nacos.server-addr}
            dataId: ${spring.application.name}-sentinel-${spring.cloud.sentinel.datasource.param-flow.nacos.rule-type}
            groupId: ${spring.profiles.active}
            rule-type: param-flow
        authority: # 黑白名单(可以随便指定名称)
          nacos:
            server-addr: ${spring.cloud.sentinel.datasource.flow.nacos.server-addr}
            dataId: ${spring.application.name}-sentinel-${spring.cloud.sentinel.datasource.authority.nacos.rule-type}
            groupId: ${spring.profiles.active}
            rule-type: authority
      eager: true # 启动时sentinel控制面板就能识别该应用
```