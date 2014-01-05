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

He is the list of all possible properties for each engine builder. Notes :
* In headers, '*' at the end of the name should be replaced by 'EngineBuilder'. 
* In property name, '*' at the beginning of the name should be replaced by 'c.g.wuic.engine.'

<table>
  <tr>
    <td colspan="5" align="center"><b>Processor</b></td>
  </tr>
  <tr>
    <td>Property key</td>
    <td>Default value</td>
    <td>Description</td>
    <td>YuiCompressorJavascript*</td>
    <td>YuiCompressorCss*</td>
  </tr>

  <tr>
    <td>*compress</td>
    <td>true</td>
    <td>Activate script processing or not</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*lineBreakPos</td>
    <td>-1</td>
    <td>Column number where a \n is inserted</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*obfuscate</td>
    <td>true</td>
    <td>Obfuscate the code or not</td>
    <td>X</td>
    <td></td>
  </tr>

  <tr>
    <td>*charset</td>
    <td>UTF-8</td>
    <td>Charset used when reading text stream</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*verbose</td>
    <td>false</td>
    <td>Being verbose or not when processing</td>
    <td>X</td>
    <td></td>
  </tr>

</table>

<table>
  <tr>
    <td colspan="5" align="center"><b>Cache</b></td>
  </tr>
  <tr>
    <td>Property key</td>
    <td>Default value</td>
    <td>Description</td>
    <td>EhCache*</td>
    <td>MemoryMap*</td>
  </tr>

  <tr>
    <td>*cache</td>
    <td>true</td>
    <td>Activate cache or not</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*timeToLive</td>
    <td>-1</td>
    <td>Maximal duration of an entry in the cache (-1 means eternal)</td>
    <td>X</td>
    <td>X</td>
  </tr>

  <tr>
    <td>*cacheProviderClass</td>
    <td>com.github.wuic.engine.impl.ehcache.DefaultEhCacheProvider</td>
    <td>Implementation of com.github.wuic.engine.CacheProvider that creates the cache</td>
    <td>X</td>
    <td></td>
  </tr>

</table>
