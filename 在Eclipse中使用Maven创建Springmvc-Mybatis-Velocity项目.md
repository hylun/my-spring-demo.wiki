本文使用的开发环境为MacOS(10.12.3)+Eclipse(Mars.2 Release (4.5.2))+Tomcat-8.0.41 

# 1.使用Maven创建项目
由于maven服务器在海外，为了加快依赖类库的下载速度，我们可以设置maven更新服设置成国内的阿里云仓库，打开{userdir}/.m2/settings.xml文件，如果不存在，请创建，修改内容如下：
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <mirrors>
        <!-- 阿里云仓库 -->
        <mirror>
            <id>alimaven</id>
            <mirrorOf>central</mirrorOf>
            <name>aliyun maven</name>
            <url>http://maven.aliyun.com/nexus/content/repositories/central/</url>
        </mirror>
        <!-- 中央仓库1 -->
        <mirror>
            <id>repo1</id>
            <mirrorOf>central</mirrorOf>
            <name>Human Readable Name for this Mirror.</name>
            <url>http://repo1.maven.org/maven2/</url>
        </mirror>
        <!-- 中央仓库2 -->
        <mirror>
            <id>repo2</id>
            <mirrorOf>central</mirrorOf>
            <name>Human Readable Name for this Mirror.</name>
            <url>http://repo2.maven.org/maven2/</url>
        </mirror>
    </mirrors> 
</settings>
```
重启Eclipse后生效。

## 创建maven项目
打开Eclipse菜单File->New->Project...->Maven->Maven Project ，填写项目信息
![创建maven项目](https://static.oschina.net/uploads/img/201703/06173534_Ri4d.png)
![创建maven项目](https://static.oschina.net/uploads/img/201703/06173247_Yvhs.png)
点Finish完成创建

选中项目，打开Eclipse菜单Project->Propertise->Project Factes 修改项目为Dynamic Web Module项目，如下图： 
![修改Factes](https://static.oschina.net/uploads/img/201703/06165203_dix8.png)
点OK，会在项目根目录创建一个WebContent目录，将WebContent修改为webapp，拖至src/main目录下

选中项目，打开Eclipse菜单Project->Propertise->Deployment Assembly  修改项目发布目录，删除src/test/java,src/test/resources，点Add...，选择Java Build Path Entries，添加Maven Dependencies，如下图： 
![修改Deploy](https://static.oschina.net/uploads/img/201703/06191839_mUfG.png)
点OK

选中项目，打开Eclipse菜单Project->Propertise->Java Build Path 添加类库依赖，如下图： 
![修改Build](https://static.oschina.net/uploads/img/201703/06181630_ITRy.png)
点Next，选择Apache Tomcat V8.0，如果没有此选项，可以通过Perferences->Servers菜单进行创建

至此Maven项目基本创建完成

# 2.集成SpringMvc
## 通过Maven引入SpringMvc类库
打开根目录的pom.xml文件，添加如下配置：
``` xml
    <properties>
        <!-- spring版本号 -->
        <spring.version>4.3.2.RELEASE</spring.version>
    </properties>
    <dependencies>
        <!-- spring -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>${spring.version}</version>
        </dependency>
    </dependencies>
```
保存，maven会自动导入spring-webmvc 4.3.2.RELEASE 版类库及其依赖的类库

在src/main/webapp/WEB-INF目录下创建web.xml文件，内容如下：
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app version="3.1" xmlns="http://xmlns.jcp.org/xml/ns/javaee"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd">

    <!-- 配置DispatchcerServlet -->
    <servlet>
        <servlet-name>springDispatcherServlet</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <!-- 配置Spring mvc下的配置文件的位置和名称 -->
        <init-param>
            <param-name>contextConfigLocation</param-name>
            <param-value>classpath:spring-mvc.xml</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>springDispatcherServlet</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>

</web-app>
```

在src/main/resources目录下创建spring-mvc.xml配置文件，内容如下：
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
    xmlns:mvc="http://www.springframework.org/schema/mvc"
    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.0.xsd
        http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-4.0.xsd">

    <!-- 配置自动扫描的包 -->
    <context:component-scan base-package="com.springmvcdemo"></context:component-scan>

</beans>
```

创建com.springmvcdemo.controllers.IndexController类，代码如下：
``` java
package com.springmvcdemo.controllers;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;

@Controller
public class IndexController {
    
    @RequestMapping("/")
    @ResponseBody
    public String index(){
        return "Hello world!";
    }

}
```

运行项目（Run As->Run on Server），打开浏览器 http://localhost:8080/springmvc-demo/ ，如果看到页面中输出"Hello world!"，表明SpringMvc基本集成成功。





