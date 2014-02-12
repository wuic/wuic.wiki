### Applying sprites best practice

You can easily apply your sprites in [css](http://www.w3schools.com/css/css_image_sprites.asp). However, combining your images takes time. This tutorial shows how WUIC help developers to generate sprites.

### The heap

Declare all your images in a classic heap:

```xml
<heap id="img" dao-builder-id="imageDao">
    <nut-path>/foo.png</nut-path>
    <nut-path>/bar.png</nut-path>
</heap>
```

### Import CSS sprites

If you have imported the underlying "img" workflow in your page, then you can assume that a CSS stylesheet with 'img_foo' and 'img_bar' classes are available so you can display each image by applying the associated class to any DOM element:

```html
<span class="img_foo"></span>
...
<span class="img_bar"></span>
```

Find a sample [here](https://github.com/gdrouet/wuic/tree/wuic-0.4.0-snapshot/samples/css-sprite-sample).

### Using Javascript sprites

For developers using a HTML5 framework like [cgSceneGraph](http://gwennaelbuchet.github.io/cgSceneGraph/), you can specify the generation of javascript sprites.

```xml
<engine-builder id="jsSprite" type="ImageAggregatorEngineBuilder">
    <properties>
        <property key="c.g.wuic.engine.spriteProviderClassName">javascript</property>
    </properties>
</engine-builder>
```

and use the following workflow-template:

```xml
<workflow-template id="tpl">
    <engine-chain>
        <engine-builder-id>jsSprite</engine-builder-id>
    </engine-chain>
</workflow-template>

<workflows>
    <workflow id-prefix="" heap-id-pattern="jsSprite" workflow-template-id="tpl"/>
</workflows>
```

Where you finally import your "img" workflow, you can use in Javascript WUIC_SPRITE['img_foo'] and WUIC_SPRITE['img_bar'] to get an object with following properties:
- x: x-position from the left inside the merged image
- y: y-position from the top inside the merged image
- w: the image width
- y: the image height
- url: the image URL

For [cgSceneGraph](http://gwennaelbuchet.github.io/cgSceneGraph/) users, you can use this [factory](https://github.com/gdrouet/wuic/blob/wuic-0.4.0-snapshot/samples/js-sprite-sample/src/main/webapp/cgsg/ext/WUICCGSGNodeImageFactory.js) and generate a CGSGNodeImage like this:

```javascript
var imageFactory = new WUICCGSGNodeImageFactory("img");
var node = imageFactory.create('img_foo');
...
```

A sample can be found [here](https://github.com/gdrouet/wuic/tree/wuic-0.4.0-snapshot/samples/js-sprite-sample/).
