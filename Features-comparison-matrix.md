<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

#### Choose the right tool

WUIC provides several features to optimize your statics. Choosing the right feature is important because they will have a different impact on your application in terms of:
- Performances: statics are optimized but an overhead can exist
- Maintainibility: how you integrate the tool has an impact when you maintain your application
- Scalibility: some compared feature can limit the power of WUIC, reducing the possibilities if you want to enhance your application

This document shows those differencies to help you make the best choice.

#### Features overview

* [No-Tag](https://github.com/wuic/wuic/wiki/basic-js-css-processing)
* Preconfigured-Tag with [JSP](https://github.com/wuic/wuic/wiki/using-jsp) or [Thymeleaf](https://github.com/wuic/wuic/wiki/using-thymeleaf)
* Per-Page-Configuration with [JSP](https://github.com/wuic/wuic-samples/blob/d7107cd6283dec411e133b3e7d6632dda907045d/js-sprite-sample/src/main/webapp/index.jsp#L7-L16) or [Thymeleaf](https://github.com/wuic/wuic-samples/blob/be90aca5b10a782a566f6fcc4cf31bcf223bf493/thymeleaf-sample/src/main/webapp/sample/scroller/index.html#L2-L13)
* [Servlet-Filter](https://github.com/wuic/wuic/wiki/filter-html#the-servletfilter)
* [Build-Time](https://github.com/wuic/wuic/wiki/Process-at-build-time)

<table>
    <tr>
        <td><b>Feature</b></td>
        <td><b>Performance</b></td>
        <td><b>Maintain</b></td>
        <td><b>Scalable</b></td>
    </tr>
    <tr>
        <td><b><i>No-Tag</i></b></td>
        <td><b><i>Good</i></b></td>
        <td><b><i>Limited</i></b></td>
        <td><b><i>Limited</i></b></td>
    </tr>
    <tr>
        <td colspan="4">Full front-end development with no server-side page generation. It becomes necessary to re-deploy your application each time a new version needs to be published. You need also to evict by yourself browser cache.</td>
    </tr>
    <tr>
        <td><b><i>Preconfigured-Tag</i></b></td></td>
        <td><b><i>Good</i></b></td>
        <td><b<i>Good</i></b></td>
        <td><b><i>Good</i></b></td>
    </tr>
    <tr>
        <td colspan="4">Server-side page generation with all configurations in one location (wuic.xml)</td>
    </tr>
    <tr>
        <td><b><i>Per-Page-Configuration</i></b></td>
        <td><b><i>Limited</i></b></td>
        <td><b><i>Good</i></b></td>
        <td><b><i>Excellent</i></b></td>
    </tr>
    <tr>
        <td colspan="4">Server-side page generation with more configurations added in each page. Perfect when having a lot of pages with dedicated statics: it's more easy to declare them in the single page using it instead of declaring them in a big wuic.xml file. Configuration is discovered when user loads the page. "c.g.w.wuicMultipleConfigInTagSupport" setting set to false helps to reduce response time.</td>
    </tr>
    <tr>
        <td><b><i>Servlet-Filter</i></b></td>
        <td><b><i>Limited</i></b></td>
        <td><b><i>Excellent</i></b></td>
        <td><b><i>Limited</i></b></td>
    </tr>
    <tr>
        <td colspan="4">Legacy pages that takes too much time to migrate to use tags. Statics are discovered when the user loads the page. Best effort mode can help to reduce response time.</td>
    </tr>
    <tr>
        <td><b><i>Build-Time</i></b></td>
        <td><b><i>Excellent</i></b></td>
        <td><b><i>Limited</i></b></td>
        <td><b><i>Good</i></b></td>
    </tr>
    <tr>
        <td colspan="4">Not necessary to reload statics at runtime. It becomes necessary to re-deploy your application each time a new version needs to be published.</td>
    </tr>
</table>