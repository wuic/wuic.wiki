### Reduce dependencies

WUIC tries to reduce as much as possible the dependencies of the project. However, we know that we will still depend of some projects because of the complexity of the feature and/or the well known API they provide.

All the design decisions explained bellow would be easier to understand if you take a look at the pom.xml of the project and our [samples](https://github.com/gdrouet/wuic/tree/master/samples).

### SLF4J as unique global dependency

We decided to use the famous SL4J API as logger facade in the WUIC project. 

Every features are based on the wuic-core artifact which comes with only one dependency : org.slf4j:sl4j-api:1.7.5

As explained by the SL4FJ documentation, you will have to add in your project the concrete logging API and its corresponding SL4J binder you want to use.

### Wrapped projects as 'provided' dependencies

A wrapped project is a project directly mentionned in a WUIC feature.

The core API provides many engines. Some of them are projects wrappers like the YuiCompressorEngine or the EhCacheEngine and their number will continue to increase in the future. Because we don't want you include all the dependencies of those projects if you don't need them, WUIC depends on them in a provided scope. It means that you have to explicitly include them in your project :

* YuiCompressor (we recommand to excluse rhino) : 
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
```

EhCache :
```xml    
    <dependency>
        <groupId>net.sf.ehcache</groupId>
        <artifactId>ehcache-core</artifactId>
        <version>2.5.3</version>
        <scope>runtime</scope>
    </dependency>
```

### Separate module for transparent use of project

Some protocols supports are included in the core (like HTTP) because they are not based on any external project.

For others like FTP or SSH, we needed to use some projects like JSCH or commons-net making the protocols easy to use. Each protocol suppport which requires additional dependencies comes in a separate module you need to include.

For instance, if you need to access your resources through FTP, include the wuic-ftp module in your pom.xml :

```xml
    <dependency>
        <groupId>com.github.wuic</groupId>
        <artifactId>wuic-ftp</artifactId>
        <version>0.3.2</version>
    </dependency>
```