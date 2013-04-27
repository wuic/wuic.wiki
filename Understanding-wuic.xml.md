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
    <td>|_____</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#factories">factories</a></td>
    <td></td>
    <td></td>
    <td></td>
    <td>The WuicResource factories usable in the context.</td>
  </tr>
  <tr>
    <td>|</td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#factory">factory</a></td>
    <td></td>
    <td></td>
    <td>Each factory creates a WuicResource thanks to a String representing its path.</td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#properties">properties</a> </td>
    <td></td>
    <td>Factory's specific properties used to build new instances.</td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td></td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#property">property</a></td>
    <td>A property used to initialize the factory. Defines a 'key' and a 'value' attributes.</td>
  </tr>
  <tr>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#groups">groups</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#group">group</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#resource">ressource</a></td>
    <td></td>
    <td>The resource defines eventually a specific factory attribute. Also has the path which allow to access it has child</td>
  </tr>
  <tr>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#configurations">configurations</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#configuration">configuration</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#aggregate">aggregate</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#compress">compress</a></td>
    <td></td>
  <tr>
    <td>|</td>
    <td></td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#cache">cache</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td></td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#charset">charset</a></td>
    <td></td>
  </tr>
  <tr>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engines">engines</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|</td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine">engine</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#requests">requests</a></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#request">request</a></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>|___</td>
    <td><a href="https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml#engine-ref">engine-ref</a></td>
    <td></td>
  </tr>
</table>

### wuic

Root tag. Nothing else.