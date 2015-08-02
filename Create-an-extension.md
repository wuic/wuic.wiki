<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

#### Why extend?

You may extend WUIC for several purposes:
- Create a new way to access nuts, this is done with a [DAO](http://wuic.github.io/apidocs/com/github/wuic/nut/dao/NutDao.html)
- Create a new nut processor, this is done with an [engine](http://wuic.github.io/apidocs/com/github/wuic/engine/Engine.html)
- Create a support for a templating project to write HTML statements that load processed nuts

#### Resolve and process nuts differently

Both [DAO](https://github.com/wuic/wuic/wiki/Data-Access-Object) and [Engines](https://github.com/wuic/wuic/wiki/Engine-configuration) can be configured in a XML configuration file. You can also do it with [Java Config](https://github.com/wuic/wuic/wiki/Configuring-with-Java-Config#use-the-contextbuilder).

To do it, WUIC provides its own annotation processor architecture which detects all classes:
- implementing NutDao, annotated [@NutDaoService](http://wuic.github.io/apidocs/com/github/wuic/nut/dao/NutDaoService.html) and declared in package com.github.wuic.dao
- extending Engine, annotated [@EngineService](http://wuic.github.io/apidocs/com/github/wuic/engine/EngineService.html) and declared in package com.github.wuic.engine

So you can create a new DAO like this:
```java
package com.github.wuic.dao;

@NutDaoService
public class MyNutDao extends AbstractNutDao {
   ...
}
```

and an engine like this:
```java
package com.github.wuic.engine;

@EngineService
public class MyEngine extends NodeEngine {
   ...
}
```

Note that the code above uses base class that help you to implement NutDao interface and extend Engine class. You will find a lot of helpers in the javadoc:
- [Abstract classes](http://wuic.github.io/apidocs/com/github/wuic/engine/core/package-summary.html) for engine with different purpose (caching, aggregating, compressing, etc).
- [AbstractNutDao](http://wuic.github.io/apidocs/com/github/wuic/nut/AbstractNutDao.html) to DAO creation

Each engine and DAO needs to be configured differently so your class may expose a constructor expecting several parameters. You need in that case to rely on [com.github.wuic.config](http://wuic.github.io/apidocs/com/github/wuic/config/package-summary.html) package which contains:
- @ConfigConstructor annotation for you constructor
- Annotations for each parameter regarding their type: String, Integer, Boolean or more global Object

For instance, an engine compressing nuts will looks like this:

```java
@EngineService
public class MyCompressEngine extends NodeEngine {

    @ConfigConstructor
    public MyCompressEngine (@BooleanConfigParam(propertyKey = "c.g.wuic.engine.compress", defaultValue = true) Boolean compress) {
        ...
    }
}
```

[ApplicationConfig](http://wuic.github.io/apidocs/com/github/wuic/ApplicationConfig.html) already contains a lot of configuration keys that you can reuse. This is required to let WUIC build the object for you regarding the properties provided in XML or JavaConfig. With the previous sample, you can now do something like that in XML:

```xml
<wuic>
   <engine-builders>
       <engine-builder id="wuicDefaultMyCompressEngineBuilder" type="MyCompressEngineBuilder">
           <property key="c.g.wuic.engine.compress">false</property>
       </engine-builder>
   </engine-builders>
</wuic>
```

WUIC generates a builder identified by '[EngineName]Builder' and by default injects a default instance identified by 'wuicDefault[BuilderName]' into the workflow. The previous configuration simply changes the default value (true to false).

You will find several extensions already provided [here](https://github.com/wuic/wuic-extensions).

#### Add support for templating project

WUIC already provides support for [JSP](https://github.com/wuic/wuic/wiki/using-jsp) and [Thymeleaf](https://github.com/wuic/wuic/wiki/using-thymeleaf) users.

Both support address the same issues:
- How to generate 1 HTTP request to load an aggregate result vs N HTTP requests when aggregation is disabled
- How to manage configurations directly injected into the template and cache it to improve performances

#### Generate script import

To generate script import, you need to loop over the list returned by the workflow process:

```java
final List<Nut> nuts = wuicFacade.runWorkflow(workflowId);

for (final Nut nut : nuts) {
    final String i = HtmlUtil.writeScriptImport(nut, IOUtils.mergePath(wuicFacade.getContextPath(), workflowId)));
}
```

Regarding your configuration, the process for a particular workflow will return a different result. For instance, the list will contain only one element per script type if aggregation is enabled, many otherwise.

#### Allow configuration from templating

You can also use the facade to specify additional configurations through templating support. You can rely on [ContextBuilderConfigurator](http://wuic.github.io/apidocs/com/github/wuic/ContextBuilderConfigurator.html) to configure the facade. For instance, imagine a Reader points to the XML declared inside your template, then you can inject it like this:
```java
wuicFacade.configure(new ReaderXmlContextBuilderConfigurator(content.getReader(), toString(),
                    wuicFacade.allowsMultipleConfigInTagSupport()));
```

Note: wuicFacade.allowsMultipleConfigInTagSupport() returns the [setting](http://wuic.github.io/apidocs/com/github/wuic/ApplicationConfig.html#WUIC_SERVLET_MULTIPLE_CONG_IN_TAG_SUPPORT) that allows to configure only once (production mode) or multiple times (development mode).

You will find full samples in [JSP](https://github.com/wuic/wuic/tree/wuic-0.5.x-snapshot/wuic/tag) and [Thymeleaf](https://github.com/wuic/wuic-extensions/tree/wuic-0.5.x-snapshot/thymeleaf) support.