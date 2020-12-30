# 引入依赖
``` xml
  <dependency>
      <groupId>com.chord.framework</groupId>
      <artifactId>chord-framework-nacos-config-starter</artifactId>
  </dependency>
```

# 自定义加密类
实现`org.springframework.security.crypto.encrypt.TextEncryptor`接口，并注册成bean
