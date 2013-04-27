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
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#builders">builders</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#builder">builder</a></td>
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
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engines">engines</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine">engine</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#requests">requests</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#request">request</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-ref">engine-ref</a></td>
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

### builders

The WuicResourceFactory builders usable in the context. Each builder will be usable from the [group](https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#group) or [resource](https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#resource) tag.

```xml
<wuic>
    <builders>
        ...
    </builders>
</wuic>
```

### builder

Each builder creates a WuicResourceFactory thanks to a set of properties. When a factory is created, it is used to build WuicResource thanks to a String represention of its path. Defines an unique ID to be referenced somewhere else. Also declares the class name as a 'class' attribute.

```xml
<wuic>
    <builders>
        <builder id="http-resource-builder" class="com.github.wuic.core.resource.impl.HttpWuicResourceBuilder">
            ...
        <builder>
    </builders>
</wuic>
```

### properties

builder's specific properties used to build new instances. Each property is related to the builder implementation.

```xml
<wuic>
    <builders>
        <builder id="http-resource-builder" class="com.github.wuic.core.resource.impl.HttpWuicResourcebuilder">
            <properties>
                ...
            </properties>
        <builder>
    </builders>
</wuic>
```

#### property

A property used to initialize the builder. Defines a 'key' attribute and a 'value' as a child node.

```xml
<wuic>
    <builders>
        <builder id="http-resource-builder" class="com.github.wuic.core.resource.impl.HttpWuicResourcebuilder">
            <properties>
                <property key="c.g.wuic.httpUserName">user</property>
                <property key="c.g.wuic.httpUserPassword">password</property>
            </properties>
        <builder>
    </builders>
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

#### engines

#### engine

#### requests

#### request

#### engine-ref