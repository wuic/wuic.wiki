<b style="color:red">WE ARE MIGRATING THE DOCUMENTATION [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Use the maven dependency

You need to add the following dependency in your pom.xml to enable the JSP support:
```xml
      <dependency>
         <groupId>com.github.wuic</groupId>
         <artifactId>wuic-tag</artifactId>
         <version>${wuic.version}</version>
      </dependency>
```

### Write your JSP code.

In your JSP, you can use the tag "wuic-config" to create a heap called "statics" that contains two nuts corresponding to your statics "foo.css" and "foo.js".

```xml
    <%@ taglib prefix="wuic-conf" uri="http://www.github.com/wuic/xml-conf" %>
    <wuic-conf:xml-configuration>
        <wuic>
            <heaps>
                <heap id="statics" dao-builder-id="wuicDefaultClasspathNutDaoBuilder">
                    <nut-path>js/foo.js</nut-path>
                    <nut-path>js/bar.js</nut-path>
                    <nut-path>css/foo.css</nut-path>
                    <nut-path>css/bar.css</nut-path>
                </heap>
            </heaps>
        </wuic>
    </wuic-conf:xml-configuration>
```

Then, under this code, just use the "wuic" tag to inject the processed nuts in the page:
```xml
    <%@ taglib prefix="wuic" uri="http://www.github.com/wuic" %>
    <wuic:html-import workflowId="statics"/>
```

Now just run the application and see the result. You may see that one combined JS and one combined CSS have been imported.