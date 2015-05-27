<b style="color:red">WE ARE MIGRATING THE DOCUMENTATION [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Use the maven dependency

You need to add the following dependency in your pom.xml to enable the thymeleaf support:
```xml
      <dependency>
         <groupId>com.github.wuic</groupId>
         <artifactId>wuic-thymeleaf</artifactId>
         <version>${wuic.version}</version>
      </dependency>
```

### Use the dialect

Use the "wuic" dialect:
```java
  templateEngine.setDialect(new WuicDialect());
```

### Create your template

In your template, you can use the element processor "config" to create a heap called "statics" that contains two nuts corresponding to your statics "foo.css" and "foo.js".

```xml
<html>
    <wuic:config>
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
    </wuic:config>
...
```

Then in your head element, just use the attribute processor "import" to inject the processed nuts in the page:
```xml
<head wuic:import="statics">
```

Now just run the application and see the result. You may see that one combined JS and one combined CSS have been imported.