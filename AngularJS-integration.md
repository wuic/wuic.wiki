<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Feature

WUIC provides out of the box an AngularJS support and optimize the templateUrl option by default! This topic gives you the details.

###  Writing your directives

AngularJS is MV* framework which advises the use of custom directives. As described in [the documentation](https://docs.angularjs.org/guide/directive):
> Best Practice: Unless your template is very small, it's typically better to break it apart into its own HTML file and load it with the templateUrl option.

This means that when AngularJS will instantiate the directive, an additional HTTP request will be executed to load the template content. This leads to two issues:
- the user must waits the HTTP request is done to see the content displayed
- you should take care of client cache, which must be burst each time you deploy a new version with a different template

### Inlining

WUIC takes care of templateUrl occurences in javascript code and replace it with a template option.

For example, imagine you have the following directory tree:

    .
    |--app
       |--myFeature
          |--directive
             `-- myDirective.js
          |--template
             `-- myTemplate.html

myTemplate.html:
```html
    <h1>My Template  Title</h1>
```
In your myDirective.js file, you can refer myTemplate.html with an URL relative to your script location:
```javascript
    myModule.directive('myDirective', function() {
       return {
           templateUrl: '../template/myTemplate.html'
       };
    });
```

When WUIC parses myTemplate.js, you will obtain something like that:
```javascript
    myModule.directive('myDirective', function() {
       return {
           template: '<h1>My Template  Title</h1>'
       };
    });
```

WUIC solves two issues:
- You save the additional HTTP request
- As each file processed by WUIC is served with a different URL each time the content change, you make sure the client cache is burst when you update the template

### Best effort

Note that in best effort mode, WUIC serves the content as fast as possible and just rewrite the template URL, without running inlining process.

### Natural Templating

If you want to mix natural templating and WUIC's AngularJS optimization feature, you must read [this important page](https://github.com/wuic/wuic/wiki/Natural-Templating-with-AngularJS).