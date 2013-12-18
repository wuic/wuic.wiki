There are several protocols to access nuts hosted in different ways : FTP, HTTP, SSH, etc. Each protocol is associated to a [NutDao](http://gdrouet.github.io/wuic/apidocs/com/github/wuic/nut/NutDao.html).

You choose to use a particular implementation of the interface when you refer a [NutDaoBuilder](http://gdrouet.github.io/wuic/apidocs/com/github/wuic/nut/NutDaoBuilder.html) in your [heap](http://gdrouet.github.io/wuic/apidocs/com/github/wuic/nut/NutsHeap.html) previously declared. In your wuic.xml, you will declare it like this :

```xml
<nut-dao-builder id="appSourceRootProvider" type="WebappNutDaoBuilder" />
```

Here are the possible classes for each protocol :
* Classpath : ClasspathNutDaoBuilder
* HTTP : HttpNutDaoBuilder
* SSH : SshNutDaoBuilder
* FTP : FtpNutDaoBuilder
* Webapp : WebappNutDaoBuilder
* Disk : DiskNutDaoBuilder
* Amazon S3 : S3NutDaoBuilder
* Google Storage : GStorageNutDaoBuilder

Each time you specify a builder, you can override its default properties. You can find each possible property in the [javadoc](http://gdrouet.github.io/wuic/apidocs/com/github/wuic/ApplicationConfig.html). For instance, you will override the FTP domain server like this :

```xml
<nut-dao-builder id="appSourceRootProvider" type="WebappNutDaoBuilder" />
    <nut-dao-builder id="sourceRootProvider" type="FtpNutDaoBuilder">
        <property key="c.g.wuic.serverDomain">mycompany.com</property>
    </nut-dao-builder>
</nut-dao-builder>
```