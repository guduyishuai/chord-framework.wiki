# 引入依赖
``` xml
  <dependency>
      <groupId>com.chord.framework</groupId>
      <artifactId>chord-framework-dubbo-starter</artifactId>
  </dependency>
```

# 配置
在dubbo.properties中配置如下几项
``` properties
  dubbo.registry.address=chord_nacos://127.0.0.1:8848?namespace=your_namespace&group=your_group&clusterName=your_cluster_name
  dubbo.metadata-report.address=chord_nacos://127.0.0.1:8848?namespace=your_namespace&group=your_group&clusterName=your_cluster_name
  dubbo.registry.protocol=nacos
  dubbo.protocol.name=nacos
```