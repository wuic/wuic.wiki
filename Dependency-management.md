<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Reduce dependencies

WUIC tries to reduce as much as possible the dependencies of the project. However, we know that we will still depend of some third party libraries because of the complexity of the feature and/or the well known API they provide.

Artifacts are organized in two major repositories:
* [core](https://github.com/wuic/wuic/): minimal configurations to get essential features in J2SE/JEE environment. It is very light and comes only with two dependencies in runtime scope.
* [extensions](https://github.com/wuic/wuic-extensions): additional features implemented on top of third-party libraries.

You can see in action design decisions explained bellow by taking a look at the pom.xml of the project and our [samples](https://github.com/wuic/wuic-samples).

### Core dependencies

##### SLF4J for logging

We decided to use the famous SL4J API as logger facade in the WUIC project.  Every features are based on the wuic-core artifact which comes this dependency: org.slf4j:sl4j-api

As explained by the SL4FJ documentation, you will have to add in your project the concrete logging API and its corresponding SL4J binder you want to use.

##### ASL Annotation Detector

ASL Annotation Detector is a very light project packaged in a single JAR. It's used by wuic-core to detect automatically extensions added by the user by scanning the classpath.

##### Provided JEE dependencies

Finally, the core repository also provide JEE supports. In addition to the wuic-core dependency, those artifacts declare additional dependencies in provided scope because they're already provided by the servlet container. 

### Extensions

Some protocols supports are included in the core (like HTTP) because they are not based on any external project.

For others like FTP or SSH, we needed to use some projects like JSCH or commons-net making the protocols easy to use. Each protocol suppport which requires additional dependencies comes in a separate module you need to include.

The issue is the same for processors. For instance, aggregation is provided by core but minification is enabled only when you add an extension which comes with third party library like YUICompressor.

If you want to use an extension which comes with specific dependencies, you'll have to put it in your pom.xml :

```xml
    <dependency>
        <groupId>com.github.wuic.extension</groupId>
        <artifactId>${wuic-extension-name}</artifactId>
        <version>${wuic-extension.version}</version>
    </dependency>
```