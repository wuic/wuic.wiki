# Home
## Design introduction

Fisrt of all don't forget to take a look at the [website](http://gdrouet.github.io/wuic/) for a general introduction ;)

### Standard approach

WUIC is designed to integrate many architectures. However, a basic one could be described by the following diagram:
<img src="http://gdrouet.github.io/wuic/wiki-images/process-overview.PNG" alt="standard"/>

* <b>Step 1</b>: the browser, through an interpreted HTML page, sends an HTTP request to the server with an URL which actually matches a mapping to a WUIC servlet
* <b>Step 2</b>: the servlet extracts from the request URI a <b>workflow</b> ID. For now, just remember that in WUIC, a workflow describes the way you want to process a set of statics. 
* <b>Step 3</b>: when a workflow needs to be executed, WUIC looks at first for the statics to be processed. They are provided by an associated <b>heap</b>. A heap is also identified by an ID and just contains a set of paths representing the statics to be loaded.
* <b>Step 4</b>: the heap just has the paths representing the statics, but it can't open the stream to them itself. It consequently uses an associated <b>DAO</b> which, thanks to a given path, can provide access to the stream. Remember: the DAO will produce a <b>nut</b>. Nut is the term that will be used everywhere in WUIC to represent your static (or you also called a resource).
* <b>Step 5</b>: once the nuts have been returned bu the heap, then a <b>chain of responsibility</b> composed of <b>engines</b> is called to process the nuts. Each engine has a particular purpose. There is an engine for caching, compressing or aggreagting nuts.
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
<img src="http://gdrouet.github.io/wuic/wiki-images/process-overview2.png" alt="standard"/>

* 1°) The page is generated on server side when the browser retrieves the page
* 2°) JSP tag/Thymeleaf dialect runs the workflow and dynamically generates HTML import with appropriate URLs.

## Caution

<font color="red">Some pages have been written for the next [major release](https://github.com/gdrouet/wuic/issues?labels=0.4.0&page=1&state=open) of WUIC. They don't match with the actual features of the official release. You will find a warning at the beginning of every concerned pages.</font>

## Tutorials
 * [Get started guide](https://github.com/gdrouet/wuic/wiki/Get-started-guide)

We are working on 0.4.0 release which will completely break 0.3.x configuration. Refer to the following guide for 0.3.5 usage:

 * [Get started guide (0.3.5)](https://github.com/gdrouet/wuic/wiki/Get-started-guide-%280.3.5%29)
 * [Migrating from 0.3.5 to 0.4.0](https://github.com/gdrouet/wuic/wiki/Migrating-to-0.4.x)

## References
 * [List of supported servers](https://github.com/gdrouet/wuic/wiki/List-of-supported-servers)
 * [License](https://github.com/gdrouet/wuic/wiki/License)
 * [FAQ](https://github.com/gdrouet/wuic/wiki/FAQ)
 * [Resource access protocol](https://github.com/gdrouet/wuic/wiki/Resource-access-protocol)
 * [DAO](https://github.com/gdrouet/wuic/wiki/Data-Access-Object)
 * [Error codes](https://github.com/gdrouet/wuic/wiki/Error-codes)

## Design
 * [Group](https://github.com/gdrouet/wuic/wiki/Group)
 * [WuicResource](https://github.com/gdrouet/wuic/wiki/WuicResource)
 * [Engine](https://github.com/gdrouet/wuic/wiki/Engine)
 * [Dependency management](https://github.com/gdrouet/wuic/wiki/Dependency-management)

## API
* [Understanding wuic.xml](https://github.com/gdrouet/wuic/wiki/Understanding-wuic.xml)
* [Core API](https://github.com/gdrouet/wuic/wiki/Core-API)
* [Javadoc](http://gdrouet.github.io/wuic/apidocs/)