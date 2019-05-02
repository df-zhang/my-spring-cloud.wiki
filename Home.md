### 本项目主要作为学习Spring-Cloud使用，如果搭建完成，可为以后工作提供便利。

简要描述下整个项目的结构

| 模块名 | 启动类 | 模块作用 | 
| --------- | --------- | ------------ |
| cloud-parent | 无 | 顶层模块，用于管理子模块、Maven的配置和依赖项 | 
| cloud-api | 无 | 接口模块，提供RPC远程调用接口，使用Spring-Cloud-OpenFeign构建 |
| cloud-auth | df.zhang.auth.AuthApplication | 鉴权服务，使用Spring-Security-OAuth2构建，用于对外提供登录鉴权服务（含第三方）及内部微服务中RPC接口调用的鉴权。 |
| cloud-base| 无 | 基础模块，提供整个项目POJO的基类、接口和一些常用工具类 |
| cloud-common | 无 | 公共配置及文件包，提供基于Spring Boot的定制化配置，不使用@Configuration，需要各应用模块在配置类或启动类中手动@Import需要的配置文件。 |
| cloud-gateway | df.zhang.gateway.GatewayApplication | 网关服务，使用Spring-Cloud-Gateway构建，提供请求转发、负载均衡、接口防刷、黑白名单等服务，在前后端分离的架构中，是后台接口的统一入口。 |

项目使用框架版本描述：

| 框架名 | 版本 | 框架作用 | 
| --------- | ------ | ------------ |
| Oralce JDK | 1.8.0_191 | JDK |
| org.projectlombok/lombok | 1.18.6 | 整个项目依赖，结合Lombok插件自动生成getter、setter、equals、hashcode等方法，简化代码 |
| spring-cloud-dependencies | Greenwich.RELEASE | Spring Cloud系列依赖包 | 
| spring-boot-dependencies | 2.1.3.RELEASE | Spring Boot系列依赖包 | 
| spring-boot-starter-undertow | 2.1.3.RELEASE | 替换默认内置tomcat为undertow |
