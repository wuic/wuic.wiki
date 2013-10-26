### Maven dependencies

Now, JSP artifact does not depend on Servlet artifact. Consequently, if nuts are served by your servlet container, then you need to explicitely import the servlet artifact:

```xml
   <dependency>
        <groupId>com.github.wuic</groupId>
        <artifactId>wuic-servlet</artifactId>
        <version>${project.version}</version>
    </dependency>
```

### 'init-param' converted to 'context-param':

Because you are not constrained to use servlet, configuration points are now independent and read by a context listener.

#### Before:

```xml
   <servlet>
        <description>WUIC servlet</description>
        <servlet-name>wuic</servlet-name>
        <servlet-class>com.github.wuic.servlet.WuicServlet</servlet-class>
        <init-param>
            <param-name>c.g.w.wuicContextPath</param-name>
            <param-value>/wuic</param-value>
        </init-param> 
        <load-on-startup>1</load-on-startup>
    </servlet>
```

#### After:

```xml
   <servlet>
        <description>WUIC servlet</description>
        <servlet-name>wuic</servlet-name>
        <servlet-class>com.github.wuic.servlet.WuicServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>

    <listener>
        <listener-class>com.github.wuic.jee.WuicServletContextListener</listener-class>
    </listener>

    <context-param>
        <param-name>c.g.w.wuicContextPath</param-name>
        <param-value>/wuic</param-value>
    </context-param> 
```