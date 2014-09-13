<b>Note:</b> for deep understanding of settings purpose declared in web.xml, you should take a look at the [WUIC configuration design](https://github.com/wuic/wuic/wiki/Configuration-structure).

Basic use case is to use WUIC inside a servlet container configured traditionally with a web.xml file.

To bootstrap WUIC, just add the following listener to your web.xml:

```xml
    <listener>
        <listener-class>com.github.wuic.jee.WuicServletContextListener</listener-class>
    </listener>
```

You can configure the execution of the listener with the following context-param.

Reminder :
```xml
    <context-param>
        <param-name>your param name</param-name>
        <param-value>your param value</param-value>
    </context-param>
```

<table>
    <tr>
        <td>Parameter name</td>
        <td>Description</td>
        <td>Default value</td>
    </tr>
    <tr>
        <td>c.g.wuic.facade.wuicContextPath</td>
        <td>Virtual base path for any nut name</td>
        <td>Empty string</td>
    </tr>
    <tr>
        <td>c.g.wuic.facade.wuicXmlPath</td>
        <td>String used to build a java.net.URL expected to point to a wuic.xml file</td>
        <td>/wuic.xml in the classpath</td>
    </tr>
    <tr>
        <td>c.g.wuic.facade.wuicXmlPathAsSystemProperty</td>
        <td>Considers the c.g.wuic.wuicXmlPath as a system property to get to build the URL</td>
        <td>false</td>
    </tr>
    <tr>
        <td>c.g.wuic.facade.useDefaultContextBuilderConfigurators</td>
        <td>Injects in WUIC the default builders to have basic NutDao and Engine available during configuration</td>
        <td>true</td>
    </tr>
    <tr>
         <td>c.g.wuic.facade.wuicMultipleConfigInTagSupport</td>
         <td>For tag support (Thymeleaf, JSP, etc) : tell to parse the configuration everytime the tag is run</td>
         <td>false</td>
    </tr>
    <tr>
         <td>c.g.wuic.facade.wuicWarmupStrategy</td>
         <td>When a context is built, a warmup strategy could be specified run all known workflows asynchronously (ASYNC), synchronously (SYNC) or not (NONE)</td>
         <td>NONE</td>
    </tr>
</table>

If you want to serve directly the statics from your webapp, you need to configure the servlet:

```xml
    <servlet>
        <description>WUIC servlet</description>
        <servlet-name>wuic</servlet-name>
        <servlet-class>com.github.wuic.servlet.WuicServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>wuic</servlet-name>
        <url-pattern>/wuic/*</url-pattern>
    </servlet-mapping>
```