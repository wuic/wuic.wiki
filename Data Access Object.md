There is several ways to access resources: FTP, HTTP, SSH, etc

WUIC access provides support for each protocol. A protocol is wrapped by a NutDao implementation which is built thanks to a NutDaoBuilder implementation. You can choose to use a protocol when you refer a NutDaoBuilder in your heap. In you wuic.xml, you will declare it like this :

```xml
    <nut-dao-builder id="sourceRootProvider" class="ClasspathNutDaoBuilder" />
```

Here are the possible classes for each protocol:
* Classpath: ClasspathNutDaoBuilder
* HTTP: HttpNutDaoBuilder
* SSH: SshNutDaoBuilder
* FTP: FtpNutDaoBuilder
* Webapp: WebappNutDaoBuilder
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
* In property name, '*' at the beginning of the name should be replaced by 'c.g.wuic.dao.'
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
  </tr>

  <tr>
    <td>*basePath</td>
    <td>N/A (*)</td>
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
    <td>*basePathAsSystemProperty</td>
    <td>false</td>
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
    <td>*contentBasedVersionNumber</td>
    <td>false</td>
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
    <td>*proxyUris</td>
    <td>null</td>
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
    <td>*pollingInterleave</td>
    <td>-1</td>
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
    <td>*regex</td>
    <td>false</td>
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
    <td>*login</td>
    <td>null</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td></td>
  </tr>

  <tr>
    <td>*password</td>
    <td>null</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td></td>
  </tr>

  <tr>
    <td>*serverDomain</td>
    <td>localhost</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*serverPort</td>
    <td>null</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*cloudBucket</td>
    <td>null</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td>X</td>
    <td></td>
  </tr>

</table>

(*) The default part for the basePath is actually the root path of the underlying protocol. It could C:\ for a disk DAO running on windows or the absolute path of the deployment directory for the webapp DAO.