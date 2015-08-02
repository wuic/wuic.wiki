<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Custom DAOs

You can configure precisely how WUIC should access nuts by defining properties in custom DAOs. This tutorial shows how to change the base path in a classpath. Contrary to the previous tutorials, we will use the wuic.xml file which needs to be placed at the root of your classpath (src/main/resources).

### Specifying custom DAOs

If default DAOs are not configured as you want, then you can declare a new configuration like this:

```xml
    <nut-dao-builders>
        <nut-dao-builder id="myDao" type="ClasspathNutDaoBuilder">
            <properties>
                <property key="c.g.wuic.dao.basePath">/scripts</property>
            </properties>
        </nut-dao-builder>
    </nut-dao-builders> 
```

Here we declare a DAO for classpath accesses which will retrieve any nut in /scripts. So, you may have something like that :

```xml
<?xml version="1.0"?>
<wuic>
    <nut-dao-builders>
        <nut-dao-builder id="myDao" type="ClasspathNutDaoBuilder">
            <properties>
                <property key="c.g.wuic.dao.basePath">/scripts</property>
            </properties>
        </nut-dao-builder>
    </nut-dao-builders> 
    <heaps>
        <heap id="css" dao-builder-id="myDao">
            <nut-path>css/foo.css</nut-path>
        </heap>
        <heap id="js" dao-builder-id="myDao">
            <nut-path>js/foo.js</nut-path>
        </heap>
    </heaps>
</wuic>
```

With two files in your classpath: /scripts/css/foo.css and /scripts/js/foo.js !

<b style="color:red;">Important note</b>

Any nuts referenced by the declared nut should be accessible from its associated DAO. Common mistake is for instance to import an image in 'background' rule inside a CSS with a path not relative to the DAO's base path associated to the CSS nut.

For instance, this confgiration won't work :
* DAO with base path '/css'
* Nut with path 'foo.css'
* An image referenced in 'foo.css' with url('image/foo.png')
* A structure like this :<br/>
|_ css/foo.css<br/>
|_ image/foo.png
 
Because the base path of the DAO associated to 'foo.js' is '/css', the image referenced in 'foo.css' will be expected to be found at '/css/image/foo.png'.

Finally, it is better to define for instance a base path called '/statics' and to have a structure like this :<br/>
|_ statics/css/foo.css<br/>
|_ statics/image/foo.png

<b style="color:red;">Another important note</b>

Another reason to specify a particular base path is to make the file research faster. If you let the default base path, a large set of unecessary files could be scanned.