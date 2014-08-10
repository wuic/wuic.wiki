Engines could be configured with specific properties used to define an engine builder. In XML, this looks like this :

```xml
    <engine-builders>
        <engine-builder id="jsSprite" type="ImageAggregatorEngineBuilder">
            <properties>
                <property key="c.g.wuic.engine.spriteProviderClassName">javascript</property>
            </properties>
        </engine-builder>
    </engine-builders>
```

The possible properties for an engine are tightly coupled to the underlying project and its purpose.

<b>Note: if you're going to configure an engine provided by an extension, make sure the dependency has been added to your pom.xml! Find available extensions [here](https://github.com/wuic/wuic-extensions)</b>

He is the list of all possible properties for each engine builder. Notes:
* In headers, '*' at the end of the name should be replaced by 'EngineBuilder'. 
* In property name, '*' at the beginning of the name should be replaced by 'c.g.wuic.engine.'
* Find description of each property [here](http://gdrouet.github.io/wuic/apidocs/constant-values.html#com.github.wuic.ApplicationConfig) 

<table>
  <tr>
    <td colspan="6" align="center"><b>Processor</b></td>
  </tr>
  <tr>
    <td>Property key</td>
    <td>Default value</td>
    <td>YuiCompressorJavascript*</td>
    <td>YuiCompressorCss*</td>
    <td>ImageCompressor</td>
    <td>HtmlCompressor</td>
  </tr>

  <tr>
    <td>*compress</td>
    <td>true</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*lineBreakPos</td>
    <td>-1</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>*preserveLineBreak</td>
    <td>false</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
  </tr>

  <tr>
    <td>*obfuscate</td>
    <td>true</td>
    <td>X</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>*charset</td>
    <td>UTF-8</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>*verbose</td>
    <td>false</td>
    <td>X</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="4" align="center"><b>Cache</b></td>
  </tr>
  <tr>
    <td>Property key</td>
    <td>Default value</td>
    <td>EhCache*</td>
    <td>MemoryMap*</td>
  </tr>

  <tr>
    <td>*bestEffort</td>
    <td>false</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*cache</td>
    <td>true</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*timeToLive</td>
    <td>-1</td>
    <td></td>
    <td>X</td>
  </tr>

  <tr>
    <td>*cacheProviderClass</td>
    <td>com.github.wuic.engine.impl.ehcache.DefaultEhCacheProvider</td>
    <td>X</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="4" align="center"><b>Aggregator</b></td>
  </tr>
  <tr>
    <td>Property key</td>
    <td>Default value</td>
    <td>TextAggregator*</td>
    <td>ImageAggregator*</td>
  </tr>

  <tr>
    <td>*aggregate</td>
    <td>true</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*packerClassName</td>
    <td>-1</td>
    <td></td>
    <td>X</td>
  </tr>

  <tr>
    <td>*spriteProviderClassName</td>
    <td>css</td>
    <td></td>
    <td>X</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="4" align="center"><b>Inspector</b></td>
  </tr>
  <tr>
    <td>Property key</td>
    <td>Default value</td>
    <td>CssInspector*</td>
    <td>JavascriptInspector*</td>
  </tr>

  <tr>
    <td>*inspect</td>
    <td>true</td>
    <td>X</td>
    <td>X</td>
  </tr>
</table>