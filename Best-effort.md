<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

By default, any engine that is able to cache process result executes the entire workflow when the desired resources are not in the cache. This operation could takes time for the first user that retrieves its page. You can consider that it won't be a problem since only the first user will be concerned. However, WUIC can do its best effort to deliver a response faster by applying synchronously only the mandatory operations.

You can enable this feature like that on your cache engine:
```xml
<engine-builder id="wuicDefaultMemoryMapCacheEngineBuilder" type="MemoryMapCacheEngineBuilder">
    <properties>
        <property key="c.g.wuic.engine.bestEffort">true</property>
    </properties>
</engine-builder>
```

Mandatory operations are:
* CSS inspection to rewrite relative URL because they are served from a different location
* Image inspection to generate a sprite if configured

In best effort mode, all other operations (aggregation, compression) will be done asynrhonously when the process result is not cached and the user will get its response faster. Of course, the result won't be optimized but you'll still improve response time in that case. Finaliy, once the asynhronous job will be done, cache will be updated and next requests will get transparently the full process result as configured.
