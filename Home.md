<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### How to read this wiki

This wiki provides the information you need for several use cases. Before indicating the specific pages to read regarding your profile, you may take a look at the [website](http://wuic.github.io/) for a general introduction ;)

Find the documentation for following purpose:
- [You want to use WUIC in your application to optimize its performance](https://github.com/wuic/wuic/wiki#i-want-to-use-wuic-in-my-application-to-optimize-its-performance)
- [You want to extend WUIC](https://github.com/wuic/wuic/wiki#i-want-to-extend-wuic)
- [You want to use WUIC in your own framework](https://github.com/wuic/wuic/wiki#i-want-to-use-wuic-in-your-own-framework)

#### I want to use WUIC in my application to optimize its performance

If you want to see WUIC directly in action and play with it, you can directly jump into our step-by-step 5 minutes tutorials in side bar on the right. You can also see several samples [here](https://github.com/wuic/wuic-samples).

However, you may be confused by the terminology and not sure to understand what exactly happen if you want to go deeper. To be fully confortable with those tutorials, we advise first to read the [General architecture and terminilogy](https://github.com/wuic/wuic/wiki#general-architecture-and-terminology) section below. The step-by-step tutorials illustrate the typical introduced architecture:
* Manage your statics with XML configuration file
* Deploy an application in a servlet container that serves your statics
* Process your raw statics at runtime
* Generate your scripts imports statements in your HTML page thanks to JSP or Thymeleaf support

After this, you'll find in the side bar the detailed documentation regarding each followed steps in the tutorials:
* [Complete XML configuration documentation](https://github.com/wuic/wuic/wiki/Understanding-wuic.xml)
* [Complete web.xml configuration](https://github.com/wuic/wuic/wiki/Configuring-web.xml)
* Available [engines](https://github.com/wuic/wuic/wiki/Engine-configuration) and [DAO](https://github.com/wuic/wuic/wiki/Data-Access-Object)

#### I want to extend WUIC

WUIC is designed to be extended easily. You will find a complete advanced tutorial [here](https://github.com/wuic/wuic/wiki/Create-an-extension).

#### I want to use WUIC in my own framework

If you want to build a part of your framework on top of WUIC, you don't have to ask your users to use XML configuration file. You can totally hide this configuration point by using [Java Config](https://github.com/wuic/wuic/wiki/Configuring-with-Java-Config).

Then you will find implementation details directly in the [javadoc](http://wuic.github.io/apidocs/index.html).

#### General architecture and terminology

WUIC is designed to integrate many architectures. However, a basic one could be described by the following diagram:
<img src="http://wuic.github.io/wiki-images/process-overview.PNG" alt="standard"/>

* <b>Step 1</b>: the browser, through an interpreted HTML page, sends an HTTP request to the server with an URL which actually matches a mapping to a WUIC servlet
* <b>Step 2</b>: the servlet extracts from the request URI a <b>workflow</b> ID. For now, just remember that in WUIC, a workflow describes the way you want to process a set of statics. 
* <b>Step 3</b>: when a workflow needs to be executed, WUIC looks at first for the statics to be processed. They are provided by an associated <b>heap</b>. A heap is also identified by an ID and just contains a set of paths representing the statics to be loaded.
* <b>Step 4</b>: the heap just has the paths representing the statics, but it can't open the stream to them itself. It consequently uses an associated <b>DAO</b> which, thanks to a given path, can provide access to the stream. Remember: the DAO will produce a <b>nut</b>. Nut is the term that will be used everywhere in WUIC to represent your static (or you also called a resource).
* <b>Step 5</b>: once the nuts have been returned by the heap, then a <b>chain of responsibility</b> composed of <b>engines</b> is called to process the nuts. Each engine has a particular purpose. There is an engine for caching, compressing or aggreagting nuts.
* <b>Step 6</b>: once nuts have been processed by engines, they are returned to the servlet. 
* <b>Step 7</b>: the servlet just opens the stream provided by each nut and write it to the HTTP response.

To be confortable with WUIC, you simply need to remember the key words used here:
* <b>Nut</b>: this is an abstraction of you static file providing its type (JS/CSS) and the stream allowing to read it
* <b>DAO</b>: the Data Access Object pattern is used to define the NutDao interface, allowing to manage nuts
* <b>Heap</b>: this is a set of nuts that you use to organize them
* <b>Engine</b>: the engine is a class which can process your nuts with a particular role (caching, aggregating, compressing, etc)
* <b>Workflow</b>: Associates a heap to a <b>chain of responsibility</b> composed of engines. This way, the workflow describes how you want to process your nuts.

### URL computation mechanism

Regarding the previous diagram, you may have a few questions. Maybe one of them is <i>"How do I know the URL pointing to my <del>static</del> nut ?"</i>.

Well, you can compute them easily if you write your application in pure HTML but if you are using JSP or Thymeleaf, WUIC provides a support to inject import statement directly into your HTML. Let's modify a little the previous diagram:
<img src="http://wuic.github.io/wiki-images/process-overview2.png" alt="standard"/>

* 1°) The page is generated on server side when the browser retrieves the page
* 2°) JSP tag/Thymeleaf dialect runs the workflow and dynamically generates HTML import with appropriate URLs.