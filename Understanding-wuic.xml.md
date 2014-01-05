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
    <td>|____</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#nut-dao-builders">nut-dao-builders</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#nut-dao-builder">nut-dao-builder</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#properties">properties</a></td>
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
    <td>|____</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#heaps">heaps</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#heap">heap</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#nut-path">nut-path</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#heap-id">heap</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#heap">heap-id</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|____</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-builders">engine-builders</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-builder">engine-builder</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#properties">properties</a></td>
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
    <td>|____</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#workflows">workflows</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#workflow">workflow</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-chain">engine-chain</a></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-builder-id">engine-builder-id</a></td>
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

or

```xml
<wuic>
    <engine-builders>
        <engine-builder id="jsSprite" type="ImageAggregatorEngineBuilder">
            <properties>
                <property key="c.g.wuic.engine.spriteProviderClassName">javascript</property>
            </properties>
        </engine-builder>
    </engine-builders>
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

A heap is identified by an unique ID and must defines a builder to use (dao-builder-id attribute). The builder is referenced thanks to its ID.

```xml
<wuic>
    <heaps>
        <heap id="common-js" dao-builder-id="classPathBuilder">
            ... 
        </heap>
    </heaps>
</wuic>
```

#### nut-path

The nut-path defines the path which allow to access a nut has child node. Finally, you can represent a set of nuts if your associated DAO considers paths as regex.

```xml
<wuic>
    <heaps>
        <heap id="common-js" default-builder="classPathBuilder"
            <nut-path>/js/common.js</nut-path>
            <nut-path>/js/misc/*.js</nut-path>
        </heap>
    </heaps>
</wuic>
```

#### heap-id

Your heap could be a composition of another heaps. Inside a heap, you can refer an existing one with "heap-id" or declare a new heap on the fly.

```xml
<wuic>
    <heaps>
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

#### workflows

The workflows describe the way the heap could be processed. They are the bridge between the heaps and the engines.

```xml
<wuic>
    <workflows>
           ...
    </workflows>
</wuic>
```

#### workflow

The workflow is declared to be applied on a set of heaps described with the "heap-id-pattern" property interpreted has a regex. Each heap's name matching the regex will be associated to a workflow identified by the heap name and eventually a prefix specified in "id-prefix" property.

Below, the example shows that a workflow will be created for each heap with a name containing "image" word. Those workflows will be named with a string starting with "sprite-".

```xml
<wuic>
    <workflows>
        <workflow id-prefix="sprite-" heap-id-pattern=".*image">
            ...
        </workflow>
    </workflows>
</wuic>
```

### engine-chain

The engines chain will refers all the engines to use when processing the workflow. They could be specified in any order, WUIC will order them by kind, especially to guarantee that cache engine will be at the head of the chain.

```xml
<wuic>
    <workflows>
        <workflow id-prefix="js-image" heap-id-pattern="sprite-">
            <engine-chain>
                ...
            </engine-chain>
        </workflow>
    </workflows>
</wuic>
```

#### engine-builder-id

The engine-builder-id contains has child text node the ID of an existing engine builder to be added in the chain of responsibility executed by the workflow.

```xml
<wuic>
    <workflows>
        <workflow id-prefix="js-image" heap-id-pattern="sprite-">
            <engine-chain>
                <engine-builder-id>jsSprite</engine-builder-id>
            </engine-chain>
        </workflow>
    </workflows>
</wuic>
```