# 引入依赖
``` xml
  <dependency>
      <groupId>com.chord.framework</groupId>
      <artifactId>chord-framework-nacos-discovery-starter</artifactId>
  </dependency>
```

# 配置
在启动类上使用`EnableDiscoveryWithNacosGroup`注解
配置文件bootstrap.yml中配置分组
``` yaml
  jreap: 
    nacos: 
      discovery: 
        group: your_group
```