# 场景
使用Tomcat启动，在Filter和Servlet可以使用`Resource`注解注入bean，而不是被识别成jndi资源

# 引入依赖
``` xml
  <dependency>
     <groupId>com.chord.framework</groupId>
     <artifactId>chord-framework-tomcat-starter</artifactId>
  </dependency>
```

# 使用方法
启动类继承`ChordTomcatServletInitializer`，重写configure方法，传入启动类
``` java
   @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder application)
    {
        return application.sources(Application.class);
    }
```