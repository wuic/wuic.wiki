####<font color="red">This page is the target description of how the wuic.xml will be deisgned in the v0.4.0 of the project !

The table bellow describes each tag and their hierarchy in the wuic.xml file :

<table>
  <tr>
    <td>Root</td>
    <td>Level 0</td>
    <td>Level 1</td>
    <td>Level 2</td>
  </tr>
  <tr>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#wuic">wuic</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|____</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#nut-dao-builders">nut-dao-builders</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#nut-dao-builder">nut-dao-builder</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#property">property</a></td>
  </tr>
  <tr>
    <td>|____</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#heaps">heaps</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#heap">heap</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#nut-path">nut-path</a></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#heap">heap</a></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#heap">heap-id</a></td>
  </tr>
  <tr>
    <td>|____</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#configurations">configurations</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#configuration">configuration</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#param">param</a></td>
  </tr>
  <tr>
    <td>|____</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-factory-builders">engine-factory-builders</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-factory-builder">engine-factory-builder</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|____</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#request-factory-builders">request-factory-builders</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#request-factory-builder">request-factory-builder</a></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-factory-builder-ref">engine-factory-builder-ref</a></td>
  </tr>
</table>

### wuic

This is simply the root tag, [nothing else matter](http://www.youtube.com/watch?v=x7bIbVlIqEc) ;)

```xml
<wuic>
    ...
</wuic>
```

### nut-dao-builders

The NutDao builders usable in the context. Each builder will be usable from the [heap](https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#heap).

```xml
<wuic>
    <nut-dao-builders>
        ...
    </nut-dao-builders>
</wuic>
```

### nut-dao-builder

Each builder creates a NutDao thanks to a set of properties. When a factory is created, it is used to build NutDao thanks to a String represention of its path. Defines an unique ID to be referenced somewhere else. Also declares the class name as a 'class' attribute.

Finally, an optional regex attribute could be specified (default value is false). If true, the nut names must be a compilable [pattern](http://docs.oracle.com/javase/1.4.2/docs/api/java/util/regex/Pattern.html). 

```xml
<wuic>
    <nut-dao-builders>
        <nut-dao-builder id="http-resource-builder" type="HttpNutDaoBuilder">
            ...
        <nut-dao-builder>
    </nut-dao-builders>
</wuic>
```

#### property

A property used to initialize the builder. Defines a 'key' attribute and a 'value' as a child node.

```xml
<wuic>
    <nut-dao-builders>
        <nut-dao-builder id="http-resource-builder" type="HttpNutDaoBuilder">
            <property key="c.g.wuic.httpServerDomain">gdrouet.github.io</property>
            <property key="c.g.wuic.httpBasePath">wuic</property>
        <nut-dao-builder>
    </nut-dao-builders>
</wuic>
```

#### heaps

Defines the different heaps of nuts you can load in your application.

```xml
<wuic>
    <heaps>
        ...
    </heaps>
</wuic>
```

#### heap

A heap is identified by an unique ID and must defines a builder to use by default (default-builder attribute). The builder is referenced thanks to its ID.

```xml
<wuic>
    <heaps>
        <heap id="common-js" default-builder="classPathBuilder">
            ... 
        </heap>
    </heaps>
</wuic>
```

#### nut-path

The nut-path defines the path which allow to access a nut has child node. Finally, you can represent a set of nuts if you associated DAO considers paths as regex.

```xml
<wuic>
    <heaps>
        <heap id="common-js" default-builder="classPathBuilder"
            <resource>/js/common.js</resource>
            <resource regex="true">/js/misc/*.js</resource>
        </heap>
        <heap id="homepage-js" dao-builder-id="classPathBuilder">
           <heap-id>common-js</heap-id>
           <heap id="homepage-js" dao-builder-id="http-resource-builder">
               <nut-path>http://com.myapp/js/foo.js</nut-path>
           </heap>
           <nut-path>js/bar.js</nut-path>
        <heap>
    </heaps>
</wuic>
```

#### engine-builders

Defines the engine builders usable in any workflow.

```xml
<wuic>
   <engine-builders>
       ...
   </engine-builders>
</wuic>
```

#### engine-builder

An EngineBuilder is always identified by an unique ID to be referenced somewhere else. Also
defines the class to be instanciated.

```xml
<wuic>
   <engine-builders>
       <engine-builders id="yuicomspressor-js" type="YuiCompressorJavascriptEngineBuilder" />
   </engine-builders>
</wuic>
```

#### request-factory-builders

Defines all the RequestFactory builders to usable when performing a invokation of a set of engines to parse a heap of resources.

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