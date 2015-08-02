<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Prerequities

You need to install first:
* JDK 1.6
* Maven 3
* Servlet container (we advise to use an [already tested server](https://github.com/gdrouet/wuic/wiki/List-of-supported-servers))

### Purpose

We are going to setup the minimal configuration to process your statics on the fly. In this exemple, we consider the following statics to be processed at the root of your maven project:
```
.
|--src
   |--main
      |--resources
         |--css
            `-- foo.css
         |--js
            `--foo.js
```

### Define your WUIC version

Define in your pom.xml a property 'wuic.version' with the latest release available on [maven central](http://search.maven.org/#search|ga|1|wuic)

### Chosing the right dependencies

We use SLF4J and WUIC comes with the API as dependency. Please refer to the [documentation](http://www.slf4j.org/manual.html) to import the logger you want.

Import the servlet support for WUIC.
```xml
     <dependency>
         <groupId>com.github.wuic</groupId>
         <artifactId>wuic-servlet</artifactId>
         <version>${wuic.version}</version>
      </dependency>
```
### Configure your web.xml

To serve processed nuts in our servlet cointainer, then you need to declare the WUIC servlet which treats all the requests from the browser inside your web.xml file.
```xml
    <servlet>
        <description>WUIC servlet</description>
        <servlet-name>wuic</servlet-name>
        <servlet-class>com.github.wuic.servlet.WuicServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
```

Choose your servlet mapping for WUIC, for instance:

```xml
    <servlet-mapping>
        <servlet-name>wuic</servlet-name>
        <url-pattern>/wuic/*</url-pattern>
    </servlet-mapping>
```

Add also an "context-param" specifying this servlet mapping in a configuration point reachable by WUIC:
```xml
    <context-param>
        <param-name>c.g.wuic.facade.contextPath</param-name>
        <param-value>/wuic</param-value>
    </context-param> 
```

And finally the listener that will lauch WUIC by reading this "init-param":
```xml
    <listener>
        <listener-class>com.github.wuic.jee.WuicServletContextListener</listener-class>
    </listener>
```

### Finalize this guide

Now follow the guide in one of the sub-sections of the menu to create your page.
* For JSP users: https://github.com/wuic/wuic/wiki/using-jsp
* For Thymeleaf users: https://github.com/wuic/wuic/wiki/using-thymeleaf