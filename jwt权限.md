# 快速开始
引入starter
``` xml
<dependency>
   <groupId>com.chord.framework</groupId>
   <artifactId>chord-framework-security-starter</artifactId>
</dependency>
```

# 启用资源服务器
请参看`jwt快速搭建`章节的`启用资源服务器`

# 加载权限
实现AuthorityService接口，并且注册成bean
``` java
public interface AuthorityService {

    LinkedHashMap<RequestMatcher, Collection<ConfigAttribute>> getAuthority();

}
```
为了方便，用户可以继承AbstractAuthorityService
``` java
protected abstract List<AuthorityModel> doGetAuthority();
```
以下提供一个简单的例子
``` java
@Bean
public AuthorityService authorityService() {
   return new AbstractAuthorityService() {

   @Override
   protected List<AuthorityModel> doGetAuthority() {
      // 可以从数据库获取
      AuthorityModel authorityModel = new AuthorityModel();
      // 请求方法类型，支持GET,POST,PUT,DELETE,传入null，表示不做限制
      authorityModel.setHttpMethod(HttpMethod.GET.name());
      // 资源地址
      authorityModel.setPartten("/test/**");
      // 角色名，角色名必须以ROLE_开头，一个资源可以对应多个角色
      authorityModel.setRoles(Arrays.asList("ROLE_CHORD"));
      return Arrays.asList(authorityModel);
   }

}
```

# 用户的权限
用户的权限是在认证服务器，认证用户身份的时候指定的，参看`jwt快速搭建`章节的`身份认证`。实现UserDetailsLoader接口,并注册成bean   
以下举一个简单的例子
``` java
@Bean
public UserDetailsLoader userDetailsLoader() {
     return (username, passwordEncoder) ->  {
        // 可以修改成从数据库获取
        List<GrantedAuthority> grantedAuthorities = new ArrayList<>();
        // 登录用户的角色
        GrantedAuthority grantedAuthority = new SimpleGrantedAuthority("ROLE_CHORD");
        grantedAuthorities.add(grantedAuthority);
        // 封装登录用户的用户名，密码，角色
        return new User("admin", passwordEncoder.encode("123456"), grantedAuthorities);
     };
} 
```