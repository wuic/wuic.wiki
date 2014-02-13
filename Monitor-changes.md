### Feature

WUIC offers to users the possibility to load external resources (configurations and nuts). This tutorial shows how to enable a polling mechanism that detects any modification.

### Polling wuic.xml

In your wuic.xml file, add the following attribute to root element:

```xml
<wuic polling-interleave-seconds="10">
    ...
</wuic>
```

Every 10 seconds, WUIC checks if the file has been modified. If it is the case, then the configuration is reloaded without need redeploy your application or restart server.

To specify a different location of wuic.xml file, you can use following init-param in web.xml:
```xml
    <servlet>
       <description>WUIC servlet</description>
       <servlet-name>wuic</servlet-name>
       <servlet-class>com.github.wuic.servlet.WuicServlet</servlet-class>
        <init-param>
            <param-name>c.g.w.wuicXmlPath</param-name>
            <param-value>file:/my_app/wuic.xml</param-value>
        </init-param>
   </servlet>
```

### Polling nuts

You can enable polling on a particular DAO like this:

```xml
<nut-dao-builder id="external-dao-builder" type="DiskNutDaoBuilder">
    <properties>
        <property key="c.g.wuic.dao.basePath">file:/my_app/statics</property>
        <property key="c.g.wuic.dao.pollingInterleave">3600</property>
    </properties>
</nut-dao-builder>
```

Each hour, all nuts creates with the DAO will be polled. If any change is detected, then both browser and server caches are evicted to reload them.
