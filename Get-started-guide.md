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

The easiest and fastest way to configure WUIC is to put in the root of your classpath a file named 'wuic.xml'.

First, declare the root tag here.

```xml
<?xml version="1.0"?>
<wuic>
    ...
</wuic>
```

Then you can declare heaps for your Javascript and CSS nuts.

```xml
<?xml version="1.0"?>
<wuic>
    <heaps>
        <heap id="css" dao-builder-id="wuicDefaultClasspathNutDaoBuilder">
            <nut-path>css/foo.css</nut-path>
        </heap>
        <heap id="js" dao-builder-id="wuicDefaultClasspathNutDaoBuilder">
            <nut-path>js/foo.js</nut-path>
        </heap>
    </heaps>
</wuic>
```

* 'id' is an unique identifier for you heap.
* 'dao-builder-id' is the identifier of a NutDao which can loads the nuts represented by the specified 'nut-path'. WUIC injects in the context default DAOs with an ID starting with 'wuicDefault' followed by the simple class name of the DAO. Those DAOs have a default configuration, here we use a 'ClasspathNutDaoBuilder' injected by default which looks for nuts at the root of the classpath. Consequently, your project must contain in your classpath /js/foo.js and /css/foo.css files.

### Import your nuts

Finally, you simply need to import your scripts into your page.

If you use the JSP tag, you can simply declare the tag inside your JSP...

```
 <%@ taglib prefix="wuic" uri="http://www.github.com/wuic" %>
```

... and import your heaps ...

```
<wuic:html-import pageName="css" />
<wuic:html-import pageName="js" />
```

If you don't use JSP, just write the imports directly in HTML :

```
<link rel="stylesheet" type="text/css" href="/wuic/css/aggregate.css">
<script src="/wuic/js/aggregate.js" type="text/javascript">
```
And that's the end ! Now consider how it will be easy to update/delete/create files on your page and keep them processed.

### Specifying custom DAOs

If default DAOs are not configured as you want, then you can declare a new configuration like this :

```xml
    <nut-dao-builders>
        <nut-dao-builder id="myDao" type="ClasspathNutDaoBuilder">
            <properties>
                <property key="c.g.wuic.dao.basePath">/scripts</property>
            </properties>
        </nut-dao-builder>
    </nut-dao-builders> 
```

Here we declare a DAO for classpath accesses which will retrieve any nut in /scripts. So, you may have something like that :

```xml
<?xml version="1.0"?>
<wuic>
    <nut-dao-builders>
        <nut-dao-builder id="myDao" type="ClasspathNutDaoBuilder">
            <properties>
                <property key="c.g.wuic.dao.basePath">/scripts</property>
            </properties>
        </nut-dao-builder>
    </nut-dao-builders> 
    <heaps>
        <heap id="css" dao-builder-id="myDao">
            <nut-path>css/foo.css</nut-path>
        </heap>
        <heap id="js" dao-builder-id="myDao">
            <nut-path>js/foo.js</nut-path>
        </heap>
    </heaps>
</wuic>
```

With two files in your classpath : /scripts/css/foo.css and /scripts/js/foo.js !

### Specifying your engines

WUIC is fully modular and use engines provided out of the box. However, caching or compressing are some tasks you may want to delegate to external APIs like YUICompressor or EhCache. We will introduce how to do this with WUIC for those two APIs.

First of all, you have to put the right dependencies in your project.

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

Then, we have to specify to WUIC that some heaps should be processed with the given EhCache and YUICompressor. But before that, let's back to the previous configuration.

```xml
    <heap id="css" dao-builder-id="myDao">
        <nut-path>css/foo.css</nut-path>
    </heap>
    <heap id="js" dao-builder-id="myDao">
        <nut-path>js/foo.js</nut-path>
    </heap>
```

```
<wuic:html-import pageName="css" />
<wuic:html-import pageName="js" />
```

At this stage, you could think that the possible imports are based on the existing heaps. That's wrong ! Actually, when you import a set of nuts, this is done through a workflow. A workflow processes some heaps with particular engines. Why we did'nt declare them before ? Because WUIC creates a workflow for each heap by default. Its ID is the heap ID so that's why you could import some nuts with the ID of your heap. In a workflow, WUIC also injects some default engines :
* A cache based on a memory map for all type of nuts
* A text aggregator for scripts
* An image aggregator and an image compressor for images

Note that there is not script compressor by default.

So if we want to specify specific engines in a workflow, we have to declare it :

```xml
    <workflows>
        <workflow id-prefix="my-" heap-id-pattern=".*">
            <without>
                <engine-builder-id>wuicDefaultMemoryMapCacheEngineBuilder</engine-builder-id>
            </without>
            <engine-chain>
                <engine-builder-id>wuicDefaultEhCacheEngineBuilder<engine-builder-id>
                <engine-builder-id>wuicDefaultYuiCompressorJavascriptEngineBuilder<engine-builder-id>
                <engine-builder-id>wuicDefaultYuiCompressorCssEngineBuilder<engine-builder-id>
            </engine-chain>
        </workflow>
    </workflows>
```

* Note that we have excluded the cache based on a memory map because we only want to use EhCache to cache nuts
* As it is done for DAOs, WUIC creates default engine builders so you can refer there ID.
* 'id-prefix' is a string that prefix the workflow ID which will be followed by the heap ID.
* 'heap-id-pattern' is a regular expression which defines the heaps to be processed by the engines specified in this workflow.
* By default, compression is enabled on YUI Compressor engines
* By default, cache is enabled in EhCache engine which looks for a cache named 'wuicCache' in a 'ehcache.xml' file at the root of the classpath. If the cache is not found, it creates a default one.

With this configuration, WUIC will pick up appropriate engines for the nuts to be processed. For instance, YUI Compressor CSS won't be applied on a heap composed of Javascript nuts. Moreover, they will be chained according to their type. For instance, caching engine is already executed first in the chain of responsibility.

* Note that if a heap is referenced in a custom workflow, then its default one won't be created.
* Also note that default engine will be injected if they are not in conflict with a specified one. In this case, cache based on memory map won't be injected because we already specify EhCache support.

Finally, you will import your heap through your custom workflow like that :

```
<wuic:html-import pageName="my-css" />
<wuic:html-import pageName="my-js" />
```