<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Additional process

Behind each process operation, an engine is run. WUIC is fully modular and use engines provided out of the box. However, caching or compressing are some tasks you may want to delegate to external APIs like YUICompressor or EhCache. We will introduce how to do this with WUIC for those two APIs.

### Specifying your engines

First of all, you have to put the right dependencies in your project.

```xml
    <dependency>
        <groupId>com.github.wuic.extensions</groupId>
        <artifactId>wuic-yuicompressor</artifactId>
        <version>${wuic.version}</version>
    </dependency>
    <dependency>
        <groupId>com.github.wuic.extensions</groupId>
        <artifactId>wuic-ehcache</artifactId>
        <version>${wuic.version}</version>
    </dependency>
```

### That's it

WUIC is able to auto-detect any extension added to the classpath and use it when processing nuts!

You'll see your scripts minified by default. Moreover, the default in-memory cache will be replaced by the EhCache support.

### Configure your engines

With a little bit more of work, you can also configure the available properties of your engines.

For each engine, WUIC creates an instance used by default when some nuts are processed. The ID always match the naming convention 'wuicDefault[engine-builder-name]'. For instance, the EHCache engine is called 'EhCacheEngine' so the builder's ID will be 'wuicDefaultEhCacheEngineBuilder'. In XML, you can override the properties of this builder by declaring it by yourself:

```xml
<engine-builders>
    <engine-builder engine-builder-id="wuicDefaultEhCacheEngineBuilder" type="EhCacheEngineBuilder">
        <properties>
            <property key="c.g.wuic.engine.cache">false</property>
        </properties>
    </engine-builder>
</engine-builders>
```

You will find all the available engines and the possible properties [here](https://github.com/wuic/wuic/wiki/Engine-configuration).