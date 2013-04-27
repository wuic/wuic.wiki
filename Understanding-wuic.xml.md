####<font color="red">This page is the target description of how the wuic.xml will be deisgned in the v0.4.0 of the project !

The table bellow describes each tag and their hierarchy in the wuic.xml file :

<table>
  <tr>
    <td>Root</td>
    <td>L. 0</td>
    <td>L. 1</td>
    <td>L. 2</td>
    <td>L. 3</td>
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
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#factories">factories</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|_________</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#factory">factory</a></td>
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

Root tag. Nothing else.

### factories

The WuicResource factories usable in the context.

### factory

Each factory creates a WuicResource thanks to a String representing its path.

### properties

Factory's specific properties used to build new instances.

#### property

A property used to initialize the factory. Defines a 'key' and a 'value' attributes.

#### groups

#### group

#### resources

The resource defines eventually a specific factory attribute. Also has the path which allow to access it has child

#### configurations

#### configuration

#### charset

#### cache

#### aggregate

#### compress

#### engines

#### engine

#### requests

#### request

#### engine-ref