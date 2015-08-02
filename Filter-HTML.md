<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Purpose

When your frameworks stack does not provide a template engine or tag support, you can't take control over the HTML generation to serve nuts provided by WUIC. In that case, WUIC provides the capability to parse HTML, extract script, process their content and replace location in the code.

### Caution

Parsing the HTML takes time. You should enable the best effort mode: if the HTML has been parsed before and the result still exists in the cache, it applies replacements. However, it just return the unparsed HTML to deliver as fast as possible the response and process scripts asynchronously.

#### Enable with XML

It's turned on like this in your wuic.xml file:
```xml
<engine-builder id="wuicDefaultMemoryMapCacheEngineBuilder" type="MemoryMapCacheEngineBuilder">
    <properties>
        <property key="c.g.wuic.engine.bestEffort">true</property>
    </properties>
</engine-builder>
```

#### Enable with JavaConfig

You can extend the HtmlParserFilter and override [this method](http://gdrouet.github.io/wuic/apidocs/com/github/wuic/servlet/HtmlParserFilter.html#configureBuilder%28com.github.wuic.ContextBuilder,%20java.lang.String,%20java.lang.String,%20byte[]%29) to set specific properties. 

```java
try {
    contextBuilder.tag("custom") // tag the configuration, always release the tag in a finally block to not face deadlock issue
                       .contextEngineDaoBuilder("wuicDefaultMemoryMapCacheEngineBuilder", "MemoryMapCacheEngineBuilder") // create a ContextNutDaoBuilder which produces DAO of type MemoryMapCacheEngineBuilder idenfified with "wuicDefaultMemoryMapCacheEngineBuilder"
                       .property("c.g.wuic.engine.bestEffort", true) // override default property of the engine by telling that best effort is enabled       
                       .toContext() // back to ContextBuilder
                       .releaseTag() // release the tag
} finally {
    contextBuilder.releaseTag();
}
```

We advise to call super method to enable basic stuff provided out of the box by the HtmlParserFilter. For more information on JavaConfig, see the [api](https://github.com/wuic/wuic/wiki/Configuring-with-Java-Config).

### The ServletFilter

If your pages are served from your application server, you can filter them with the HTML filter:

```xml
<filter>
    <filter-name>htmlParserFilter</filter-name>
    <filter-class>com.github.wuic.servlet.HtmlParserFilter</filter-class>
</filter>

<filter-mapping>
    <filter-name>htmlParserFilter</filter-name>
    <url-pattern>/html/*</url-pattern>
</filter-mapping>
```

The zero-config approach uses behind the scene a DAO built like this:
```java
    /**
     * <p>
     * Creates a new {@link NutDao} from the {@link com.github.wuic.nut.dao.jee.WebappNutDao} builder.
     * </p>
     *
     * @return the nut DAO
     * @throws BuilderPropertyNotSupportedException if {@link com.github.wuic.ApplicationConfig#CONTENT_BASED_VERSION_NUMBER} property not supported
     */
    protected NutDao createDao() throws BuilderPropertyNotSupportedException {
        final NutDao def = contextBuilder.nutDao("wuicDefault" + RequestDispatcherNutDao.class.getSimpleName() + "Builder");

        if (def == null) {
            final ObjectBuilder<NutDao> b = wuicFacade.newNutDaoBuilder(RequestDispatcherNutDao.class.getSimpleName() + "Builder");
            return NutDao.class.cast(b.build());
        } else {
            return def;
        }
    }
```

Of course WUIC considers a RequestDispatcherNutDao to access nuts from scripts location referenced in the HTML. A RequestDispatcherNutDao always hash the content to compute version number, which is fine here because this is the only possible technique for scripts declared inside HTML.

Note that by default the method checks if any DAO named "wuicDefaultRequestDispatcherNutDaoBuilder" exists so you can easily override its settings by declaring a DAO with the same ID in your wuic.xml file.

You can change the DAO to be used inside the filter:
- Subclass the HtmlParseFilter
- Override the createDao() method
- Use your custom ServletFilter in web.xml

### Complete sample

You have the sample [here](https://github.com/wuic/wuic-samples/tree/wuic-0.5.x-snapshot/js-css-sample).

### At build time

Filtering the HTML at build time is also possible with the static-helper-maven-plugin. [See](https://github.com/wuic/wuic/wiki/Process-at-build-time).

