### Purpose

WUIC could be integrated without necessarily use the XML configuration API. All configuration points in for XML are directly provided by a Java API which could be preferred in several use cases, especially for frameworks that want integrate WUIC.

### Use and configure through the facade

WUIC provides its [facade](http://gdrouet.github.io/wuic/apidocs/index.html) which helps to invoke workflow and configure mainly:
- DAOs (the way you access nuts)
- Heaps (the sets of nuts)
- Engines (the different transformations applied on nuts)
- The chains (the engines called to process the heaps)

You can create a new facade like this:

```java
final WuicFacade facade = WuicFacade.newInstance("/statics", true);
```

First parameter indicates where the processed nuts will be served on your HTTP server. Here all the URLs will be rewritten using this prefix during process (like background-url inside CSS). This means that the result of any process must be reached from this root path (http://localhost/statics for instance).

Second parameter is a boolean indicated if the facade should injects DAOs and engines with default settings to configure faster.

To see default instances (identified by 'wuicDefault[BuilderType]', for instance wuicDefaultTextAggregatorEngineBuilder for the default instance of TextAggregatorEngine) :
* See [this attribute](https://github.com/gdrouet/wuic/blob/master/modules/core/src/main/java/com/github/wuic/nut/NutDaoBuilderFactory.java#L67) for DAOs
* See [this attribute](https://github.com/gdrouet/wuic/blob/wuic-0.4.0-snapshot/modules/core/src/main/java/com/github/wuic/engine/EngineBuilderFactory.java#L63) for engines

For default properties:
* See [this page](https://github.com/gdrouet/wuic/wiki/Data-Access-Object) for DAOs
* See [this page](https://github.com/gdrouet/wuic/wiki/Engine-configuration) for engines

