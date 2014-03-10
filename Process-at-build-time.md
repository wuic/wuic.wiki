### 1°) Purpose

Processing at build time could be a great solution for different use cases:
- Statics are not served by your application server
- Application server can't reach the server that serves statics to upload it
- You don't use any Java application server but you use maven to package your application
- You don't need to reload some configuration/statics at runtime and you want to reduce as much as possible the resources consumed at runtime by WUIC on your application server.

There are one benefit and one concern of build time solution: 
* Benefit: build time processing will turn to 0 the overhead induced by WUIC at runtime
* Concern: no polling to reload both configuration and nuts at runtime

### 2°) Configure your pom.xml

You can use the static-helper-maven-plugin that is commonly configured like that in the build section of your pom.xml:

```xml

<plugin>
    <groupId>com.github.wuic.plugins</groupId>
    <artifactId>static-helper-maven-plugin</artifactId>
    <version>${project.version}</version>
    <executions>
        <execution>
            <phase>generate-resources</phase>
            <goals>
                <goal>process</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <xml>src/main/resources/wuic.xml</xml>
        <relocateTransformedXml>true</relocateTransformedXml>
        <output>${build.finalName}</output>
    </configuration>
</plugin>
```

Here we define the following configuration options:
* xml: the wuic.xml file location (which is configured as usual)
* relocateTransformedXml: when set to true, after statics have been processed, the plugin will move a transformed wuic.xml file to your target directory to allow the servlet to serve the result of the process from the application server.
* output: base path where results are written by the plugin

### 3°) Complete sample

You have the sample [here](https://github.com/gdrouet/wuic/blob/master/samples/build-time-sample/pom.xml). 

