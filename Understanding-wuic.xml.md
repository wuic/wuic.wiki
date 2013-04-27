####<font color="red">This page is the target description of how the wuic.xml will be deisgned in the v0.4.0 of the project !

The table bellow describes each tag and their hierarchy in the wuic.xml file :

<table>
  <tr>
    <td>Root</td>
    <td>Level 0</td>
    <td>Level 1</td>
    <td>Level 2</td>
    <td>Level 3</td>
  </tr>
  <tr>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#wuic">wuic</a></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#resource-factory-builders">resource-factory-builders</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#resource-factory-builder">resource-factory-builder</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#properties">properties</a> </td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#property">property</a></td>
  </tr>
  <tr>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#groups">groups</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#group">group</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#resource">ressource</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#configurations">configurations</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#configuration">configuration</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#aggregate">aggregate</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#compress">compress</a></td>
    <td></td>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#cache">cache</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#charset">charset</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-factory-builders">engine-factory-builders</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-factory-builder">engine-factory-builder</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#request-factory-builders">request-factory-builders</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#request-factory-builder">request-factory-builder</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-factory-builder-ref">engine-factory-builder-ref</a></td>
    <td></td>
  </tr>
</table>

### wuic

This is simply the root tag, [nothing else matter](http://www.youtube.com/watch?v=x7bIbVlIqEc) ;)

```xml
<wuic>
    ...
</wuic>
```

### resource-factory-builders

The WuicResourceFactory builders usable in the context. Each builder will be usable from the [group](https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#group) or [resource](https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#resource) tag.

```xml
<wuic>
    <resource-factory-builders>
        ...
    </resource-factory-builders>
</wuic>
```

### resource-factory-builder

Each builder creates a WuicResourceFactory thanks to a set of properties. When a factory is created, it is used to build WuicResource thanks to a String represention of its path. Defines an unique ID to be referenced somewhere else. Also declares the class name as a 'class' attribute.

```xml
<wuic>
    <resource-factory-builders>
        <resource-factory-builder id="http-resource-builder" class="com.github.wuic.resource.impl.HttpWuicResourceBuilder">
            ...
        <resource-factory-builder>
    </resource-factory-builders>
</wuic>
```

### properties

builder's specific properties used to build new instances. Each property is related to the builder implementation.

```xml
<wuic>
    <resource-factory-builders>
        <resource-factory-builder id="http-resource-builder" class="com.github.wuic.resource.impl.HttpWuicResourcebuilder">
            <properties>
                ...
            </properties>
        <resource-factory-builder>
    </resource-factory-builders>
</wuic>
```

#### property

A property used to initialize the builder. Defines a 'key' attribute and a 'value' as a child node.

```xml
<wuic>
    <resource-factory-builders>
        <resource-factory-builder id="http-resource-builder" class="com.github.wuic.resource.impl.HttpWuicResourcebuilder">
            <properties>
                <property key="c.g.wuic.httpUserName">user</property>
                <property key="c.g.wuic.httpUserPassword">password</property>
            </properties>
        <resource-factory-builder>
    </resource-factory-builders>
</wuic>
```

#### groups

Defines the different groups of resources you can load in your application.

```xml
<wuic>
    <groups>
        ...
    </groups>
</wuic>
```

#### group

A group is identified by an unique ID and must defines a builder to use by default (defaultBuilder attribute). The builder is referenced thanks to its ID.

```xml
<wuic>
    <groups>
        <group id="common-js" defaultBuilder="classPathBuilder">
            ... 
        </group>
    </groups>
</wuic>
```

#### resources

The resources are the compositions of the group.

```xml
<wuic>
    <groups>
        <group id="common-js" defaultBuilder="classPathBuilder">
            <resources>
                ...
            </resources>
        <group>
    </groups>
</wuic>
```

#### resource

The resource defines eventually a specific builder attribute. Also hold the path which allow to access it has child node. A group could also be considered as a resource in order to compose your group with other groups.

```xml
<wuic>
    <groups>
        <group id="common-js" defaultBuilder="classPathBuilder">
            <resources>
                <resource>/js/common.js</resource>
            </resources>
        </group>
        <group id="homepage-js" defaultBuilder="http-resource-builder">
            <resources>
                <group ref-id="common-js" />    
                <resource builder="classPathBuilder">/js/foo.hs</resource>
                <resource>http://media.myapp.com/js/bar.js</resource>
            </resources>
        <group>
    </groups>
</wuic>
```

#### configurations

Defines all the configurations you want to apply when parsing a group of resources.

```xml
<wuic>
   <configurations>
       ...
   </configurations>
</wuic>
```

#### configuration

A configuration is always identified by an ID to be referenced at runtime. Also defines the 'type' of resource it will support. Possible values :
* JAVASCRIPT
* CSS
* SPRITE

```xml
<wuic>
   <configurations>
       <configuration id="production-js" type="JAVASCRIPT">
           ...
       </configuration>
   </configurations>
</wuic>
```

#### charset

The configuration tells through this property the charset to use when parsing text resources. Default is UTF-8.

```xml
<wuic>
   <configurations>
       <configuration id="production-js" type="JAVASCRIPT">
           <charset>UTF-8</charset>
       </configuration>
   </configurations>
</wuic>
```

#### cache

The configuration indicates through this property to engines which support caching if it should cache or not. Default value is true.

```xml
<wuic>
   <configurations>
       <configuration id="production-js" type="JAVASCRIPT">
           <cache>true</cache>
       </configuration>
   </configurations>
</wuic>
```

#### aggregate


The configuration indicates through this property to engines which support aggregation if it should aggregateor not. Default value is true.

```xml
<wuic>
   <configurations>
       <configuration id="production-js" type="JAVASCRIPT">
           <aggregate>true</aggregate>
       </configuration>
   </configurations>
</wuic>
```

#### compress


The configuration indicates through this property to engines which support compression if it should compress or not. Default value is true.

```xml
<wuic>
   <configurations>
       <configuration id="production-js" type="JAVASCRIPT">
           <compress>true</compress>
       </configuration>
   </configurations>
</wuic>
```

#### engine-factory-builders

Defines the WuicEngineFactory builders usable in any request.

```xml
<wuic>
   <engine-factory-builders>
       ...
   </engine-factory-builders>
</wuic>
```

#### engine-factory-builder

A WuicEngineFactoryBuilder is always identified by an unique ID to be referenced somewhere else. Also
defines the class to be instanciated.

```xml
<wuic>
   <engine-factory-builders>
       <engine-factory-builders id="yuicomspressor-js" class="com.github.wuic.engine.impl.yuicompressor.YuiCompressorEngineFactoryBuilder" />
   </engine-factory-builders>
</wuic>
```

#### request-factory-builders

Defines all the RequestFactory builders to usable when performing a invokation of a set of engines to parse a group of resources.

```xml
<wuic>
   <request-factory-builders>
       ...
   </request-factory-builders>
</wuic>
```

#### request-factory-builder

A RequestFactory builder is always identified by an unique ID to be referenced somewhere else.

```xml
<wuic>
   <request-factory-builders>
       <request-factory-builder id="js-request">
           ...
       </request-factory-builder>
   </request-factory-builders>
</wuic>
```

#### engine-factory-builder-ref

Referenced to an EngineFactory builder. Order of declaration in the RequestFactory builder will be kept when created Engine will be chained.


```xml
<wuic>
   <request-factory-builders>
       <request-factory-builder id="js-request">
           <engine-factory-builder-ref>ehcache</engine-factory-builder-ref>
           <engine-factory-builder-ref>yuicompressor-js</engine-factory-builder-ref>
       </request-factory-builder>
   </request-factory-builders>
</wuic>
```