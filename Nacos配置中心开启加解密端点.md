# 引入依赖
``` xml
  <dependency>
      <groupId>com.chord.framework</groupId>
      <artifactId>chord-framework-nacos-config-starter</artifactId>
  </dependency>
```

# 配置
在启动类上添加注解`EnableNacosEncryptionRestApi`
配置请求路径前缀，默认是default
``` yaml
chord: 
  nacos:  
    config:  
      prefix: your_prefix
```

# 使用方法
## 加密
- 请求地址your_prefix/encrypt，请求方式post，参数为要加密的内容
- 请求地址your_prefix/encrypt/{name}/{profiles}，请求方式post，参数为要加密的内容

## 解密
- 请求地址your_prefix/decrypt，请求方式post，参数为要解密的内容
- 请求地址your_prefix/decrypt/{name}/{profiles}，请求方式post，参数为要加密的内容