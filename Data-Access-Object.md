<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

There are several ways to access resources:
- inside your webapp (Classpath, WAR, RequestDispatcher)
- or outside (FTP, HTTP, SSH, etc)

WUIC access provides support for each protocol. A protocol is wrapped by a NutDao implementation which is built thanks to a NutDaoBuilder implementation. You can choose to use a protocol when you refer a NutDaoBuilder in your heap. In your wuic.xml, you will declare it like this:

```xml
    <nut-dao-builder id="sourceRootProvider" class="ClasspathNutDaoBuilder" />
```

Here are the possible classes for each protocol:
* RequestDispatcher: RequestDispatcherNutDaoBuilder (typically for statics under src/main/webapp)
* Classpath: ClasspathNutDaoBuilder (typically for statics under src/main/resources)
* Webapp: WebappNutDaoBuilder (typically for statics under src/main/webapp/WEB-INF except src/main/webapp/WEB-INF/lib which is ignored)
* HTTP: HttpNutDaoBuilder
* SSH: SshNutDaoBuilder
* FTP: FtpNutDaoBuilder
* Disk: DiskNutDaoBuilder
* Amazon S3: S3NutDaoBuilder
* Google Storage: GStorageNutDaoBuilder

<b>Note: if you're going to configure a DAO provided by an extension, make sure the dependency has been added to your pom.xml! Find available extensions [here](https://github.com/wuic/wuic-extensions)</b>

Each time you specify a class, you can override its default properties. For instance, you will override the FTP domain server like this:

```xml
    <nut-dao-builder id="sourceRootProvider" class="FtpNutDaoBuilder">
        <property key="c.g.wuic.serverDomain">mycompany.com</property>
    </nut-dao-builder>
```

Not all properties are supported by each builder. Here is a table which describe them and their support by builder.

Note :
* In property name, '*' at the beginning of the name should be replaced by 'c.g.wuic.'
* Find description of each property [here](http://gdrouet.github.io/wuic/apidocs/constant-values.html#com.github.wuic.ApplicationConfig) 

<table>
  <tr>
    <td>Property key</td>
    <td>Default value</td>
    <td>Disk</td>
    <td>Classpath</td>
    <td>Webapp</td>
    <td>FTP</td>
    <td>SSH</td>
    <td>GStorage</td>
    <td>S3</td>
    <td>HTTP</td>
    <td>RequestDispatcher</td>
  </tr>

  <tr>
    <td>*dao.basePath</td>
    <td>N/A (*)</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*dao.basePathAsSystemProperty</td>
    <td>false</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*dao.contentBasedVersionNumber</td>
    <td>false</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td></td>
  </tr>

  <tr>
    <td>*dao.proxyUris</td>
    <td>null</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*dao.pollingInterleave</td>
    <td>-1</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*dao.regex</td>
    <td>false</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>*dao.wildcard</td>
    <td>false</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>*dao.login</td>
    <td>null</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>*dao.password</td>
    <td>null</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>*dao.serverDomain</td>
    <td>localhost</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td></td>
  </tr>

  <tr>
    <td>*dao.serverPort</td>
    <td>null</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td></td>
  </tr>

  <tr>
    <td>*dao.cloudBucket</td>
    <td>null</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>*computeVersionAsynchronously</td>
    <td>true</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*fixedVersionNumber</td>
    <td>null</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
  </tr>
</table>

(*) The default part for the basePath is actually the root path of the underlying protocol. It could C:\ for a disk DAO running on windows or the absolute path of the deployment directory for the webapp DAO.