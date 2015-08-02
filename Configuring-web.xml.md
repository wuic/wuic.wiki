<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

<b>Note:</b> for deep understanding of settings purpose declared in web.xml, you should take a look at the [WUIC configuration design](https://github.com/wuic/wuic/wiki/Configuration-structure).

Basic use case is to use WUIC inside a servlet container configured traditionally with a web.xml file.

To bootstrap WUIC, just add the following listener to your web.xml:

```xml
    <listener>
        <listener-class>com.github.wuic.jee.WuicServletContextListener</listener-class>
    </listener>
```

You can configure the execution of the listener with the following context-param.

Reminder for default implementation:
```xml
    <context-param>
        <param-name>your param name</param-name>
        <param-value>your param value</param-value>
    </context-param>
```

<b>Note those who don't want use init-param:</b> you will see the particular 'c.g.wuic.initParameterClass' init-param in the table below. If you want to provide parameters in a different way, specify an implementation of 'com.github.wuic.util.BiFunction' (inspired from Java 8). It must be parameterized with String type only. The first parameter of apply() expects the key and the second parameter the default value. The method returns the value associated to the given key. If you set this 'init-param', no other init-param with a key mentionned bellow will be interpreted since your implementation will be used.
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
    <tr>
         <td>c.g.wuic.initParameterClass</td>
         <td>Indicates the com.github.wuic.util.BiFunction implementation which retreives a value for a given parameter. Of course, default implementation relies on "init-param" in web.xml file.</td>
         <td>Internal 'InitParamProperties' class</td>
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