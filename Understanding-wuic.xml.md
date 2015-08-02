<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

<b>Note:</b> for deep understanding of wuic.xml file purpose, you should take a look at the [WUIC configuration design](https://github.com/wuic/wuic/wiki/Configuration-structure).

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
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-wuic">wuic</a></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|____</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-nut-dao-builders">nut-dao-builders</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-nut-dao-builder">nut-dao-builder</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-properties">properties</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-property">property</a></td>
  </tr>
<tr>
    <td>|____</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-nut-filter-builders">nut-filter-builders</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-nut-filter-builder">nut-filter-builder</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-properties">properties</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-property">property</a></td>
  </tr>
  <tr>
    <td>|____</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-heaps">heaps</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-heap">heap</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-nut-path">nut-path</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-heap-id">heap</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-heap">heap-id</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|____</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-engine-builders">engine-builders</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-engine-builder">engine-builder</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-properties">properties</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-property">property</a></td>
  </tr>
  <tr>
    <td>|____</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-workflow-templates">workflow-templates</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-workflow-template">workflow-template</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-engine-chain">engine-chain</a></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-engine-builder-id">engine-builder-id</a></td>
  </tr>
  <tr>
    <td>|____</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-workflows">workflows</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>|_________</td>
    <td><a href="https://github.com/wuic/wuic/wiki/Understanding-wuic.xml#wiki-workflow">workflow</a></td>
    <td></td>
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

### nut-filter-builders

The NutFilter builders usable in the context. Each builder will be used inside the context

```xml
<wuic>
    <nut-filter-builders>
        ...
    </nut-filter-builders>
</wuic>
```

### nut-filter-builder

Each builder creates a NutFiler thanks to a set of properties. Objects are built thanks to a String represention of its path. Defines an unique ID to be referenced somewhere else. Also declares the class name as a 'class' attribute. When any [heap](https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#heap) is built from the context, its paths are previously filtered with all defined filters.

```xml
<wuic>
    <nut-filter-builders>
        <nut-filter-builder id="remove-regex-filter-builder" type="RegexRemoveNutFilterBuilder">
            ...
        <nut-filter-builder>
    </nut-filter-builders>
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
       <engine-builder id="yuicomspressor-js" type="YuiCompressorJavascriptEngineBuilder" />
   </engine-builders>
</wuic>
```

#### properties

The properties define a list of settings for both 'nut-dao-builder' and 'engine-builder' elements.

```xml
<wuic>
    <nut-dao-builders>
        <nut-dao-builder id="http-resource-builder" type="HttpNutDaoBuilder">
            <properties>
                ...
            <properties>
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
                ...
            </properties>
        </engine-builder>
    </engine-builders>
</wuic>
```

#### property

A property used to initialize the builder. Defines a 'key' attribute and a 'value' as a child node.

```xml
<wuic>
    <nut-dao-builders>
        <nut-dao-builder id="http-resource-builder" type="HttpNutDaoBuilder">
            <properties>
                <property key="c.g.wuic.httpServerDomain">gdrouet.github.io</property>
                <property key="c.g.wuic.httpBasePath">wuic</property>
            <properties>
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

The nut-path defines the path that allows to access a nut has child node. Finally, you can represent a set of nuts if your associated DAO considers paths as regex.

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

#### workflow-templates

The workflow templates describe the way the nut could be processed.

```xml
<wuic>
    <workflow-templates>
           ...
    </workflow-templates>
</wuic>
```

#### workflow-template

The workflow template is declared to contain a list of engines. It is identified with an unique ID.

Below, the example shows that a workflow template will be created and identified with 'tpl' ID.

```xml
<wuic>
    <workflow-templates>
        <workflow-template id="tpl">
            ...
        </workflow-template>
    </workflow-templates>
</wuic>
```

### engine-chain

The engines chain will refers all the engines to use when processing the workflow. They could be specified in any order, WUIC will order them by kind, especially to guarantee that cache engine will be at the head of the chain.

```xml
<wuic>
    <workflow-templates>
        <workflow-template id-prefix="js-image" heap-id-pattern="sprite-">
            <engine-chain>
                ...
            </engine-chain>
        </workflow-template>
    </workflow-templates>
</wuic>
```

#### engine-builder-id

The engine-builder-id contains has child text node the ID of an existing engine builder to be added in the chain of responsibility executed by the workflow.

```xml
<wuic>
    <workflow-templates>
        <workflow-template id-prefix="js-image" heap-id-pattern="sprite-">
            <engine-chain>
                <engine-builder-id>jsSprite</engine-builder-id>
            </engine-chain>
        </workflow-template>
    </workflow-templates>
</wuic>
```

#### workflows

The workflows are the bridge between the heaps and the workflow template that list the engines to use.

```xml
<wuic>
    <workflows>
           ...
    </workflows>
</wuic>
```

#### workflow

The workflow is declared to be applied on a set of heaps described with the "heap-id-pattern" property interpreted as a regex. Each heap's name matching the regex will be associated to a workflow identified by the heap name and eventually a prefix specified in "id-prefix" property.

The workflow is always built on top of a template referenced with "workflow-template-id" property.

Below, the example shows that a workflow will be created for each heap with a name containing "image" word. Those workflows will be named with a string starting with "sprite-".

```xml
<wuic>
    <workflows>
        <workflow id-prefix="sprite-" workflow-template-id="tpl" heap-id-pattern=".*image" />
    </workflows>
</wuic>
```

Another possibility is to replace "id-prefix" attribute by an "id" attribute. In this case, only one workflow is created identified by the value in the "id" attribute. This workflow is associated to a heap which is a composition of all heaps with an ID matching the "heap-id-pattern" attribute regex value.

```xml
<wuic>
    <workflows>
        <workflow id="workflow" workflow-template-id="tpl" heap-id-pattern=".*image" />
    </workflows>
</wuic>
```