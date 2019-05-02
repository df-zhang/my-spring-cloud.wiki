## 1. 为什么要使用Spring-Security
选择安全框架，Apache的Shiro已经提供了足够强大且灵活的权限管理功能，它的优势在于简单易于上手。

但若要结合Spring-Cloud微服务框架来使用，就需要考虑功能更多更全更容易与Spring-Cloud整合的Spring-Security了，毕竟Spring-Cloud已经在主流框架中有着不可撼动的地位。

> 本项目采用Spring-Cloud(Spring Boot 2.x)搭建，并考虑了开放接口服务和第三方登录服务，因此从技术选型上来说，提供OAuth2 Server和OAuth2 Client模块的Spring-Security更加适合。

阅读官方文档，能够发现Spring-Security提供的模块特别多：

| 模块 | 说明 |
| ------ | ------ |
| spring-security-remoting | 集成 Spring-Remoting的安全校验 |
| spring-security-web | 提供网页安全校验，基于URL的访问控制 |
| spring-security-ldap | LDAP轻量目录访问协议功能模块 |
| spring-security-oauth2-\* | 用户资源授权功能模块 | 
| spring-security-acl | 访问控制列表功能模块 |
| spring-security-cas | 单点登录功能模块 |
| spring-security-openid | openId功能模块 |
 
## 2. 快速集成Spring-Security
```
# 如果你的项目使用了Spring-Boot
<dependencies>
    <!-- ... other dependency elements ... -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
</dependencies>

# 如果没有使用Spring-Boot，可以考虑这样做
<dependencyManagement>
    <dependencies>
        <!-- ... other dependency elements ... -->
        <dependency>
            <groupId>org.springframework.security</groupId>
            <artifactId>spring-security-bom</artifactId>
            <version>5.1.4.RELEASE</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
<dependencies>
    <!-- ... other dependency elements ... -->
    <dependency>
        <groupId>org.springframework.security</groupId>
        <artifactId>spring-security-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.security</groupId>
        <artifactId>spring-security-config</artifactId>
    </dependency>
</dependencies>
```
**编写Java Configuration -- SecurityConfigurer**
```
import org.springframework.context.annotation.*;
import org.springframework.security.config.annotation.web.configuration.*;
import org.springframework.security.core.userdetails.*;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;

/**
 * Spring Security配置类
 *
 * @author df.zhang Email: 84154025@qq.com
 * @version 1.0.0
 * @date 2019-04-21
 */
@EnableWebSecurity
@Configuration
public class SecurityConfigurer extends WebSecurityConfigurerAdapter {
    /**
     * 这段代码描述为Spring-Security启动项目创建一个admin账户，角色为ADMIN。
     * 该用户信息保存在内存中，项目停止时会被清除。
     *
     * @return org.springframework.security.core.userdetails.UserDetailsService
     * @date 2019-05-02 16:12:05
     * @author df.zhang
     * @since 1.0.0
     */
    @Override
    @Bean
    public UserDetailsService userDetailsService() {
        InMemoryUserDetailsManager manager = new InMemoryUserDetailsManager();
        manager.createUser(User.withUsername("admin")
                .password("{noop}password")
                .roles("ADMIN").build());
        return manager;
    }
}
```
启动后访问服务地址，会跳出Spring自带的登录页面，输入账号密码即可登录成功。
### 2.1.  配置PasswordEncoder
在账号配置中能够看到密码使用了```{noop}```作为前缀，这是一种类似明文密码的写法，但事实上在DaoAuthenticationProvider类中第90行代码```!passwordEncoder.matches(presentedPassword, userDetails.getPassword())```校验密码正确性时，userDetails中的password是```{bcrypt}```开头的，当然这是Spring-Security的默认处理。

它的具体实现是```org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder```，BCrypt这个算法很有趣，首先它足够安全，其次它足够慢，因此需要在安全和效率中间做个取舍，那就是使用够快且和别人的不一样的MD5&SHA-1。
#### - 借助apache-commons-codec来实现MD5和SHA-1算法。
```
<dependency>
    <groupId>commons-codec</groupId>
    <artifactId>commons-codec</artifactId>
</dependency>
```
```
import org.apache.commons.codec.digest.DigestUtils;
import org.springframework.security.crypto.password.PasswordEncoder;
import java.util.Objects;

/**
 * 密码加密器，使用{@link DigestUtils}将密码转换为16位长度的MD5字节数组，
 * 然后与预先设置好的SALT数组交叉合并，得到最终32位长度的字节数组，转换为SHA-1字符串。
 *
 * @author df.zhang Email: 84154025@qq.com
 * @date 2019-05-02
 * @since 1.0.0
 */
public class CustomPasswordEncoder implements PasswordEncoder {
    private static final byte[] SALT = DigestUtils.md5("@~df.zhang~@");
    private static final int ENCODE_LEN = 32;
    private static final int JUMP = 2;


    @Override
    public String encode(CharSequence rawPassword) {
        assert Objects.nonNull(rawPassword);
        byte[] rawBytes = DigestUtils.md5(rawPassword.toString());
        byte[] encodeBytes = new byte[ENCODE_LEN];
        // 将两个字节数组交叉组合成一个字节数组，循环中可实现某个数组反转
        for (int i = 0, j = 0; i < ENCODE_LEN; i += JUMP, j++) {
            encodeBytes[i] = rawBytes[j];
            encodeBytes[i + 1] = SALT[j];
        }
        return DigestUtils.sha1Hex(encodeBytes);
    }

    @Override
    public boolean matches(CharSequence rawPassword, String encodedPassword) {
        return encode(rawPassword).equals(encodedPassword);
    }
}
```
> 在粗略的百万次测试中，大部分生成时间都在1500纳秒左右，也就是一秒钟可生成66万次，比网上资料所说直接MD5差一半，但至少要比0.3秒一次的BCrypt强很多。

#### - 回到SecurityConfigurer中，将CustomPasswordEncoder 注册到Spring Ioc容器，并重新配置内存账户。
```
public class SecurityConfigurer extends WebSecurityConfigurerAdapter {

    /**
     * 使用自定义的密码加密工具，其实现类为{@link CustomPasswordEncoder}
     *
     * @return org.springframework.security.crypto.password.PasswordEncoder
     * @date 2019-05-02 17:23:25
     * @author df.zhang
     * @since 1.0.0
     */
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new CustomPasswordEncoder();
    }

    @Resource
    private PasswordEncoder passwordEncoder;

    /**
     * 这段代码描述为Spring-Security启动项目创建一个admin账户，角色为ADMIN。
     * 该用户信息保存在内存中，项目停止时会被清除。
     * 使用密码加密工具后，内存账户的密码不能再直接配置为明文，需要进行加密。
     *
     * @return org.springframework.security.core.userdetails.UserDetailsService
     * @date 2019-05-02 16:12:05
     * @author df.zhang
     * @since 1.0.0
     */
    @Override
    @Bean
    public UserDetailsService userDetailsService() {
        InMemoryUserDetailsManager manager = new InMemoryUserDetailsManager();
        manager.createUser(User.withUsername("admin")
                .password(passwordEncoder.encode("password"))
                .roles("ADMIN").build());
        return manager;
    }
}
```
### 2.2.  配置UserDetailsService
项目需要兼容多种平台的用户，自然单库单表的用户无法满足需求，甚至第三方的登录也需要容纳进来。所以现在的UserDetailsService仅仅只是一个雏形。

**新建用户状态常量类UserStateEnum。**
```

/**
 * 用户状态枚举类
 *
 * @author df.zhang Email: 84154025@qq.com
 * @date 2019-05-02
 * @since 1.0.0
 */
public enum UserStateEnum {

    /**
     * 用户正常
     */
    ENABLED(0),
    /**
     * 用户已禁用
     */
    DISABLED(1),
    /**
     * 用户被锁定
     */
    LOCKED(2),
    /**
     * 用户已过期
     */
    EXPIRED(3),
    /**
     * 项目授权已过期
     */
    CREDENTIALS_EXPIRED(4);

    private int state;

    UserStateEnum(int state) {
        this.state = state;
    }

    public int getState() {
        return this.state;
    }

    static UserStateEnum[] VALUES = UserStateEnum.values();

    public static UserStateEnum findByState(int state) {
        for (UserStateEnum userStateEnum : VALUES) {
            if (userStateEnum.state == state) {
                return userStateEnum;
            }
        }
        return ENABLED;
    }
}
```
**新建自定义的UserDetails，里面的所有属性最好只能在初始化时设置，即没有set方法。**
```
import df.zhang.auth.constant.UserStateEnum;
import org.springframework.security.core.*;
import java.util.Collection;

/**
 * 自定义的{@link UserDetails}实现类，存放用户登录信息。
 * 用户校验不是在{@link UserDetailsService}中完成，而是在各种provider中。
 * 所以需要将用户名和密码存放进来，校验成功后会放入缓存（redis）。
 *
 * @author df.zhang Email: 84154025@qq.com
 * @date 2019-05-02
 * @since 1.0.0
 */
public class CustomUserDetails implements UserDetails {
    private long userId;
    private String username;
    private String password;
    private UserStateEnum state;

    public CustomUserDetails(long userId, String username, String password, UserStateEnum state) {
        this.userId = userId;
        this.username = username;
        this.password = password;
        this.state = state;
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return null;
    }

    public long getUserId() {
        return userId;
    }

    @Override
    public String getPassword() {
        return password;
    }

    @Override
    public String getUsername() {
        return username;
    }

    @Override
    public boolean isAccountNonExpired() {
        return state != UserStateEnum.EXPIRED;
    }

    @Override
    public boolean isAccountNonLocked() {
        return state != UserStateEnum.LOCKED;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return state != UserStateEnum.CREDENTIALS_EXPIRED;
    }

    @Override
    public boolean isEnabled() {
        return state == UserStateEnum.ENABLED;
    }
}
```
**新建UserDetailsService实现类**
```
import df.zhang.auth.constant.UserStateEnum;
import lombok.extern.slf4j.Slf4j;
import org.springframework.security.core.userdetails.*;

/**
 * 自定义的用户信息载入类，当输入用户名在平台数据库中不存在时，允许类中抛出异常{@link UsernameNotFoundException}
 *
 * @author df.zhang Email: 84154025@qq.com
 * @date 2019-05-02
 * @since 1.0.0
 */
@Slf4j
public class CustomUserDetailsServiceImpl implements UserDetailsService {
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        log.info("用户名[{}]尝试登录。", username);
        if (!"admin".equals(username)) {
            throw new UsernameNotFoundException(username);
        }
        return new CustomUserDetails(1L, "admin", "7445b0991419189b5c3848d2195f3cb9f99c3a25", UserStateEnum.ENABLED);
    }
}
```
**调整SecurityConfigurer中UserDetailsService的配置**
```
@Override
@Bean
public UserDetailsService userDetailsService() {
    return new CustomUserDetailsServiceImpl();
}
```
可以尝试修改用户状态为不同类型的值，看看结果是什么样的。

### 2.3. 调整登录接口和响应
到目前为止，登录都是使用Spring的默认接口（“/login”）来实现，它提供了一个简单的登录页面和错误处理。但实际项目应用中，当前后端分离，当APP对接，这个默认接口就显得毫无意义。

重写SecurityConfigurer中的方法configure(HttpSecurity http)
```
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
                // 禁用匿名
                .anonymous().disable()
                // 配置所有请求都至少是登录用户才能访问
                .authorizeRequests()
                .anyRequest()
                .authenticated()
                .and()
                // 配置表单登录，此处可以改登录路径
                .formLogin()
                // 配置成功帮助类，输出2000
                .successHandler((request, response, authentication) -> {
                    ApiResult<CustomUserDetails> apiResult = new ApiResult<>();
                    apiResult.setCode(2000);
                    apiResult.setMsg("Success");
                    apiResult.setRes((CustomUserDetails) authentication.getPrincipal());
                    response.setStatus(HttpServletResponse.SC_OK);
                    response.setContentType(MediaType.APPLICATION_JSON_UTF8_VALUE);
                    response.getWriter().print(JsonUtils.serialize(apiResult));
                    response.getWriter().flush();
                })
                // 配置失败帮助类，输出2001
                .failureHandler(((request, response, exception) -> {
                    ApiResult<String> apiResult = new ApiResult<>();
                    apiResult.setCode(2001);
                    apiResult.setMsg("Failed");
                    apiResult.setErrCode("Username.NotFound");
                    apiResult.setErrMsg(exception.getMessage());
                    response.setStatus(HttpServletResponse.SC_OK);
                    response.setContentType(MediaType.APPLICATION_JSON_UTF8_VALUE);
                    response.getWriter().print(JsonUtils.serialize(apiResult));
                    response.getWriter().flush();
                }));
    }
```
重启后重新登录，成功时：
```
{
	"code": 2000,
	"msg": "Success",
	"res": {
		"userId": 1,
		"username": "admin",
		"password": "7445b0991419189b5c3848d2195f3cb9f99c3a25",
		"enabled": true,
		"accountNonExpired": true,
		"accountNonLocked": true,
		"credentialsNonExpired": true
	}
}
```
失败时：
```
{
	"code": 2001,
	"msg": "Failed",
	"errCode": "Username.NotFound",
	"errMsg": "用户名或密码错误"
}
```
ApiResult类参考：[ApiResult.java](https://github.com/df-zhang/my-spring-cloud/blob/master/cloud-api/src/main/java/df/zhang/base/pojo/ApiResult.java)
JsonUtils类参考：[JsonUtils.java](https://github.com/df-zhang/my-spring-cloud/blob/master/cloud-common/src/main/java/df/zhang/util/JsonUtils.java)
完整POM文件参考：[auth-pom.xml](https://github.com/df-zhang/my-spring-cloud/blob/master/cloud-auth/pom.xml)

简单总结：
最开始配置时，Spring-Security默认提供了一套基于Form表单的配置，该配置为：
```
	protected void configure(HttpSecurity http) throws Exception {
	        http.formLogin();
	 }
```
若查看其源码，可以看到它初始化了一个名为FormLoginConfigurer的配置器（**表单登录配置器**）。
```
	public FormLoginConfigurer<HttpSecurity> formLogin() throws Exception {
		return getOrApply(new FormLoginConfigurer<>());
	}
```
```FormLoginConfigurer```中注册了一个名为```UsernamePasswordAuthenticationFilter```的过滤器（**用户名密码身份验证过滤器**）。
```
	public UsernamePasswordAuthenticationFilter() {
		super(new AntPathRequestMatcher("/login", "POST"));
	}
```
过滤器拦截所有方法为POST的“/login”请求，并生成了```UsernamePasswordAuthenticationToken```实例（**用户名密码身份验证令牌**），最后调用```AuthenticationManager```（**身份验证管理器**）的方法```authenticate(Authentication authentication)```来进行身份验证。

而具体的验证过程则由```AuthenticationProvider```（**身份验证提供者**）来完成。
```
public class ProviderManager implements AuthenticationManager, MessageSourceAware,
		InitializingBean {
	public Authentication authenticate(Authentication authentication)
			throws AuthenticationException {
		for (AuthenticationProvider provider : getProviders()) {
			if (!provider.supports(toTest)) {
				continue;
			}
		}
	}
}
```
一般来说```AuthenticationManager```的实现类都会是```ProviderManager ```，```AuthenticationProvider```的实现类则是在配置PasswordEncoder时提到过的```DaoAuthenticationProvider```（**Dao身份验证提供者**）。

当然如果进入调试，会发现中```UsernamePasswordAuthenticationFilter```的```ProviderManager```中并没有任何提供者，而是则是在```ProviderManager```的parent中有一个```DaoAuthenticationProvider```，用户名密码的验证就是在```DaoAuthenticationProvider```中实现的。

这些配置都是在formLogin()之前完成的，若要深究其流程，就需要对Spring-Security有个系统的了解。

## 3. None
