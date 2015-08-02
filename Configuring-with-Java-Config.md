<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Purpose

WUIC could be integrated without necessarily use the XML configuration API. All XML configuration points are directly provided by a Java API which could be preferred in several use cases, especially for frameworks that want integrate WUIC.

<b>Note:</b> for deep understanding of Java Config purpose, you should take a look at the [WUIC configuration design](https://github.com/wuic/wuic/wiki/Configuration-structure).

### Create the facade

WUIC provides its [facade](http://wuic.github.io/apidocs/com/github/wuic/WuicFacade.html) which helps to invoke workflow and configure mainly:
- DAOs (the way you access nuts)
- Heaps (the sets of nuts)
- Engines (the different transformations applied on nuts)
- The chains (the engines called to process the heaps)

You can create a new facade like this:

```java
final WuicFacade facade = new WuicFacadeBuilder().contextPath("/statics").build();
```

We indicate the processed nuts will be served on your HTTP server from "/statics". Here all the URLs will be rewritten using this prefix during process (like background-url inside CSS). This means that the result of any process must be reached from this root path (http://localhost/statics for instance).

By default the facadeinjects DAOs and engines with default settings to make your configuration faster. This could be disabled with:

```java
final WuicFacade facade = new WuicFacadeBuilder().noDefaultContextBuilderConfigurator().build();
```

Check the javadoc to see other configurations points exposed by the [WuicFacadeBuilder](http://wuic.github.io/apidocs/com/github/wuic/WuicFacadeBuilder.html).

Default instances are created for all DAOs / Engine discovered in the classpath by WUIC. They are identified by 'wuicDefault[SimpleClassName][Builder]', for instance wuicDefaultTextAggregatorEngineBuilder for the default instance of TextAggregatorEngine) :
* See [this package](http://wuic.github.io/apidocs/com/github/wuic/nut/dao/core/package-summary.html) for DAOs
* See [this package](http://wuic.github.io/apidocs/com/github/wuic/engine/core/package-summary.html) for engines

For default properties:
* See [this page](https://github.com/wuic/wuic/wiki/Data-Access-Object) for DAOs
* See [this page](https://github.com/wuic/wuic/wiki/Engine-configuration) for engines

Additional DAOs and Engine will be available regarding the extensions you add to your classpath.

### Configure the facade

To configure the facade, you can extend [ContextBuilderConfigurator](http://wuic.github.io/apidocs/index.html?com/github/wuic/ContextBuilderConfigurator.html) and implement its two abstract methods:
* [getTag()](http://wuic.github.io/apidocs/com/github/wuic/ContextBuilderConfigurator.html#getTag()): identifies all the settings you perform in your class. This helps WUIC to keep them when other configurators want to reset their previous operations.
* [internalConfigure(ContextBuilder)](http://wuic.github.io/apidocs/com/github/wuic/ContextBuilderConfigurator.html#internalConfigure(com.github.wuic.ContextBuilder)): the [ContextBuilder](http://gdrouet.github.io/wuic/apidocs/index.html?com/github/wuic/ContextBuilder.html) used inside the facade where you can define everything you need.

For instance:

```java
public class MyContextBuilderConfigurator extends XmlContextBuilderConfigurator {

    /**
     * {@inheritDoc}
     */
    @Override
    public int internalConfigure(final ContextBuilder ctxBuilder) {
        // ...
    }

    /**
     * {@inheritDoc}
     */
    @Override
    public String getTag() {
        return "myCfg";
    }
}
```

Then you can inject your configurator in your facade like this:
```java
facade.configure(new MyContextBuilderConfigurator());
```

### Use the ContextBuilder

When you want to manipulate the ContextBuilder, you can do something like this:

```java
try {
    final Context ctx = contextBuilder.tag("custom")                                     // tag the configuration, always release the tag in a finally block to not face deadlock issue
                       .contextNutDaoBuilder("daoId", "FtpNutDaoBuilder")                // create a ContextNutDaoBuilder which produces DAO of type FtpNutDaoBuilder idenfified with "daoId"
                       .property("c.g.wuic.dao.basePath", "/statics")                    // override default property of the DAO by telling that any path specified to this DAO is relative to /static                   
                       .toContext()                                                      // back to ContextBuilder
                       .heap("heap", "daoId", "dark.js", "vador.js")                     // create a heap using "daoId" with two nuts "darth.js" and "vader.js"
                       .contextEngineBuilder("engineId", "TextAggregatorEngineBuilder")  // create a ContextEngineBuilder which produces engine of type TextAggregatorEngine idenfified with "engineId"
                       .toContext()                                                      // back to ContextBuilder
                       .template("tpl", new String[]{"engineId"})                        // creates a template "tpl" that describes a process that call the "engineId"
                       .workflow("starwarsWorkflow", true, "heap", "tpl")                // creates a workflow "starwarsWorkflow" for the heap "heap" that follows the process described by "tpl"
                       .releaseTag()                                                     // release the tag before build
                       .build();
} finally {
    contextBuilder.releaseTag();
}
```

If WUIC has injected default DAOs and engines, you can refer any of them:

```java
contextBuilder
    .tag(getTag())
    .template("tpl", new String[]{"wuicDefaultTextAggregatorEngineBuilder"})
    .heap("heap", "wuicDefaultWebappNutDaoEngineBuilder", "foo.js")
    .releaseTag();
```

### Run a workflow

Finally, when your facade has been configured, you can then run any created workflow like this:

```java
// Contains one nut
final List<Nut> nut = facade.runWorkflow("starwarsWorkflow");

nut.get(0).getName(); // aggregate.js
nut.get(0).openStream(); // InputStream
```

Note that the facade is thread safe so you can use it with concurrency.