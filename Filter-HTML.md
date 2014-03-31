### Purpose

When your frameworks stack does not provide a template engine or tag support, you can't take control over the HTML generation to serve nuts provided by WUIC. In that case, WUIC provides the capability to parse HTML, extract script, process their content and replace location in the code.

Parsing the HTML takes time. You should enable the best effort mode: if the HTML has been parsed before and the result still exists in the cache, it applies replacements. However, it just return the unparsed HTML to deliver as fast as possible the response and process scripts asynchronously. It's turned on like this in your wuic.xml file:
```xml
<engine-builder id="wuicDefaultMemoryMapCacheEngineBuilder" type="MemoryMapCacheEngineBuilder">
    <properties>
        <property key="c.g.wuic.engine.bestEffort">true</property>
    </properties>
</engine-builder>
```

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

The is zero-config approach which uses behing the scene a DAO built like this:
```java
    /**
     * <p>
     * Creates a new {@link NutDao} from the {@link WebappNutDaoBuilder}.
     * </p>
     *
     * @return the nut DAO
     * @throws BuilderPropertyNotSupportedException if {@link ApplicationConfig#CONTENT_BASED_VERSION_NUMBER} property not supported
     */
    protected NutDao createDao() throws BuilderPropertyNotSupportedException {
        final WebappNutDaoBuilder b = new WebappNutDaoBuilder();
        return NutDao.class.cast(b.property(ApplicationConfig.CONTENT_BASED_VERSION_NUMBER, Boolean.TRUE).build());
    }
```

Of course WUIC considers a WebappNutDao to access nuts from scripts location referenced in the HTML. It also hash the content to compute version number because this is the only possible technique for scripts declared inside HTML.

You can change the DAO to be used inside the filter:
- Subclass the HtmlParseFilter
- Override the createDao() method
- Use your custom ServletFilter in web.xml

### At build time

The static-helper-maven-plugin can also parse your HTML page at build time.

Just a heap that resolves the HTML pages:

```xml
<heap id="html" dao-builder-id="htmlClasspathNutDaoBuilder">
    <nut-path>.*.html</nut-path>
</heap>
```

Then, according to the output location, you will find the transformed HTML files. The extracted scripts are also copied. All files are stored under a directory named with the version number. This way you can deploy the directories in your application server to serve new paths not in the browser cache when content files change.

If you want WUIC skips files referenced by the HTML file, you can use the "data-wuic-skip" attribute in the tag:

```html
<script data-wuic-skip src="script-to-skip.js"></script>
```

This is useful when WUIC does not already supports some features, like fonts usage in CSS.