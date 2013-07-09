There is several protocols to access resources which are hosted in different ways : FTP, HTTP, SSH, etc

WUIC access provide support for each protocol. You choose to use a protocol when you refer a [WuicResourceFactoryBuilder](http://gdrouet.github.io/wuic/apidocs/com/github/wuic/resource/WuicResourceFactoryBuilder.html) in your [group](http://gdrouet.github.io/wuic/apidocs/com/github/wuic/FilesGroup.html) previously declared. In you wuic.xml, you will declare it like this :

```xml
    <resource-factory-builder id="sourceRootProvider" class="com.github.wuic.resource.impl.classpath.ClasspathWuicResourceFactoryBuilder" />
```

Here are the possible classes for each protocol :
* Classpath : com.github.wuic.resource.impl.classpath.ClasspathWuicResourceFactoryBuilder
* HTTP : com.github.wuic.resource.impl.http.HttpWuicResourceFactoryBuilder
* SSH : com.github.wuic.ssh.SshWuicResourceFactoryBuilder
* FTP : com.github.wuic.ftp.FtpWuicResourceFactoryBuilder
* Webapp : com.github.wuic.servlet.WebappWuicResourceFactoryBuilder
* Disk : com.github.wuic.resource.impl.disk.DiskWuicResourceFactoryBuilder
* Amazon S3 : com.github.wuic.s3.S3WuicResourceFactoryBuilder
* Google Storage : com.github.wuic.gstorage.GStorageWuicResourceFactoryBuilder

Each time you specify a class, you can override its default properties. You can find each possible property in the [javadoc](http://gdrouet.github.io/wuic/apidocs/com/github/wuic/ApplicationConfig.html). For instance, you will override the FTP domain server like this :

```xml
    <resource-factory-builder id="sourceRootProvider" class="com.github.wuic.ftp.FtpWuicResourceFactoryBuilder">
        <property key="c.g.wuic.ftpServerDomain">mycompany.com</property>
    </resource-factory-builder>
```