This guide will show you how to integrate the WUIC library inside your project and how you can configure it.

### Prerequities

You need to install first :
* JDK 1.6
* Maven 3
* Servlet container (we advise to use Jetty 8 or Tomcat 7 which have been already tested)

### Define your WUIC version

Define in your pom.xml a property 'wuic.version' with the latest release available on [maven central](http://search.maven.org/#search|ga|1|wuic)

### Chosing the right dependencies

We use SLF4J and WUIC comes with the API as dependency. Please refer to the [documentation](http://www.slf4j.org/manual.html) to import the logger you want.

Currently, we require the use of YUICompressor and EHCache to cache and compress. You need to explicitely import them.

```xml
    <dependency>
        <groupId>com.yahoo.platform.yui</groupId>
        <artifactId>yuicompressor</artifactId>
        <version>2.3.6</version>
        <scope>runtime</scope>
        <exclusions>
            <exclusion>
                <groupId>rhino</groupId>
                <artifactId>js</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
    <dependency>
        <groupId>net.sf.ehcache</groupId>
        <artifactId>ehcache-core</artifactId>
        <version>2.5.3</version>
        <scope>runtime</scope>
    </dependency>
```

If you use JSP, add this dependency to your pom.xml :
```xml
     <dependency>
         <groupId>com.github.wuic</groupId>
         <artifactId>wuic-tag</artifactId>
         <version>${wuic.version}</version>
      </dependency>
```

To integrate the WUIC library into your application, you have the choice between two maven dependencies. It depends of the use of JSPs to build the pages in your applicatoin.

In this case, you will be able to use the JSP tag !

If you don't use JSP, you can't use the tag so just add this dependency :
```xml
     <dependency>
         <groupId>com.github.wuic</groupId>
         <artifactId>wuic-servlet</artifactId>
         <version>${wuic.version}</version>
      </dependency>
```

If you need some extensions to support FTP or SSH, you can refer to the [dependency management](https://github.com/gdrouet/wuic/wiki/Dependency-management) section to see how it works !

### Configure your web.xml

You need to declare the WUIC servlet which will treat all the requests from the client side inside your web.xml.

```xml
    <servlet>
        <description>WUIC servlet</description>
        <servlet-name>wuic</servlet-name>
        <servlet-class>com.github.wuic.servlet.WuicServlet</servlet-class>
        <init-param>
            <param-name>c.g.w.wuicContextPath</param-name>
            <param-value>/wuic/</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>
```

Note that you need to specify the context path which handles the WUIC's requests as an init-param only if you use the JSP tag. In that case, the path must be the same as chosen in the servlet mapping :

```xml
    <servlet-mapping>
        <servlet-name>wuic</servlet-name>
        <url-pattern>/wuic/*</url-pattern>
    </servlet-mapping>
```

### Configure your wuic.xml

The wuic.xml files drives the configuration to applied and the resources to treat by WUIC. It should be at the root of the classpath (typically placed in src/main/resources).

First of all, add those lines :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE wuic SYSTEM 'http://capgemini.com/wuic/wuic.dtd'>
<wuic ehcache-provider="com.github.wuic.configuration.impl.DefaultEhCacheProvider">
    <resource-factory-builders>
        <resource-factory-builder id="sourceRootProvider" class="com.github.wuic.resource.impl.classpath.ClasspathWuicResourceFactoryBuilder" />
    </resource-factory-builders>
</wuic>
```

* ehcache-provider is the class which provides the cache to use if you want to enable it. Currently WUIC uses explicitely EhCache to cache the resources but it will change in the future. So for the moment, if you want to cache what WUIC does, provide an ehcache.xml file at the root of your classpath and declare a cache named 'wuicCache'.
* resource-factory-builder: specifies the way the resources will be loaded. Here we use a builder which looks inside the classpath. It means that we will add the resources in src/main/resources in order to find them at runtime.

Add the groups as a sibling of sourceRootProviders tag :

```xml
    <groups>
        <group id="js" configuration="yuicompressor-js" default-builder="sourceRootProvider">
            <file>js/tiger.js</file>
            <file>js/dragon.js</file>
        </group>
	<group id="css" configuration="yuicompressor-css" default-builder="sourceRootProvider">
		<file>css/style.css</file>
		<file>css/foo.css</file>
	</group>
    </groups>
```

We declare two groups of resources :
* A group 'js' which contains Javascript files in src/main/resources/js and uses a configuration 'yuicompressor-js'
* A group 'css' which contains CSS files in src/main/resources/css and uses a configuration 'yuicompressor-css'

Finally, we just have to specify the configurations previously mentionned. Add the following configurations tag as a sibling of the groups tag :

```xml
    <configurations>
        <configuration id="yuicompressor-css" type="CSS">
		<aggregate>true</aggregate>
		<charset>UTF-8</charset>
		<compress>true</compress>
		<yuiLineBreakPos>-1</yuiLineBreakPos>
	</configuration>
        <configuration id="yuicompressor-js" type="JAVASCRIPT">
            <cache>true</cache>
            <aggregate>true</aggregate>
            <charset>UTF-8</charset>
            <compress>true</compress>
            <yuiLineBreakPos>-1</yuiLineBreakPos>
            <yuiDisableOptimizations>false</yuiDisableOptimizations>
            <yuiMunge>true</yuiMunge>
            <yuiPreserveAllSemiColons>false</yuiPreserveAllSemiColons>
            <yuiVerbose>true</yuiVerbose>
        </configuration>
    </configurations>
```

* yuicompressor-css : a configuration typed for CSS. We activate the cache, the aggregation and the compression. Behind the scene, WUIC uses YUICompressor to minimify CSS. You can see settings related to this library.

* yuicompressor-js : a configuration typed for JAVASCRIPT. As the previous configuration, we have the same basics and use YUICompressor to minimify Javascript too.

The final result may looks like this :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE wuic SYSTEM 'http://capgemini.com/wuic/wuic.dtd'>
<wuic ehcache-provider="com.github.wuic.configuration.impl.DefaultEhCacheProvider">
    <resource-factory-builders>
        <resource-factory-builder id="sourceRootProvider" class="com.github.wuic.resource.impl.classpath.ClasspathWuicResourceFactoryBuilder" />
    </resource-factory-builders>
    <groups>
        <group id="js" configuration="yuicompressor-js" default-builder="sourceRootProvider">
            <file>js/tiger.js</file>
            <file>js/dragon.js</file>
        </group>
	<group id="css" configuration="yuicompressor-css" default-builder="sourceRootProvider">
		<file>css/style.css</file>
		<file>css/foo.css</file>
	</group>
    </groups>
    <configurations>
	<configuration id="yuicompressor-css" type="CSS">
		<aggregate>true</aggregate>
		<charset>UTF-8</charset>
		<compress>true</compress>
		<yuiLineBreakPos>-1</yuiLineBreakPos>
	</configuration>
        <configuration id="yuicompressor-js" type="JAVASCRIPT">
            <cache>true</cache>
            <aggregate>true</aggregate>
            <charset>UTF-8</charset>
            <compress>true</compress>
            <yuiLineBreakPos>-1</yuiLineBreakPos>
            <yuiDisableOptimizations>false</yuiDisableOptimizations>
            <yuiMunge>true</yuiMunge>
            <yuiPreserveAllSemiColons>false</yuiPreserveAllSemiColons>
            <yuiVerbose>true</yuiVerbose>
        </configuration>
    </configurations>
</wuic>
```

### Import your resources

Finally, you simply need to import your scripts into your page.

If you use the JSP tag, you can simply declare the tag inside your JSP...

```
 <%@ taglib prefix="wuic" uri="http://www.github.com/wuic" %>
```

... and import your groups ...

```
<wuic:html-import pageName="css" />
<wuic:html-import pageName="js" />
```

If you don't use JSP, just write the imports directly in HTML :

```
<link rel="stylesheet" type="text/css" href="/wuic/css/?file=aggregate.css">
<script src="/wuic/js/?file=aggregate.js" type="text/javascript">
```
And that's the end ! Now consider how it will be easy to update/delete/create files on your page and keep them aggregated and compressed.