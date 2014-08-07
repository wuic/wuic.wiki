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