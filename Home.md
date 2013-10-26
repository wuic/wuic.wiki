# Home
## Introduction

Fisrt of all don't forget to take a look at the [website](http://gdrouet.github.io/wuic/) ;)

### Standard approach

WUIC is designed to integrate many architecture, but the simplest one could be described by the following diagram

<img src="http://gdrouet.github.io/wuic/wiki-images/process-overview.PNG" alt="standard"/>

Step 1: the browser, through an interpreted HTML page, sends an HTTP request to the server with an URL which actually matches a mapping to a WUIC servlet
Step 2: the servlet extracts from the request URI a workflow ID. For now, just remember that in WUIC, a workflow describes the way you want to process a set of statics. 
Step 3: when a workflow needs to be executed, WUIC looks at first for the statics to be processed. They are provided by an associated heap. A heap is also identified by an ID and just contains a set of paths representings the statics to be loaded.
Step 4: the heap just have the paths representing the statics, but it can't open the stream to them itself. It consequently uses an associated DAO which, thanks to a given path, can provide access to the stream. Remember: the DAO will produce a nut. This is the term that will be used everywhere in WUIC to represent your static (or you also called a resource).
Step 5: once the nuts have been returned bu the heap, then a chain of responsibility composed of engines is called to process the nuts. Each engine has a particular purpose. There is an engine for caching, compressing or aggreagting nuts.
Step 6: once nuts have been processed by engines, they are returned to the servlet. 
Step 7: the servlet just open the stream provided by each nut and write it to the HTTP response.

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