<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Purpose

Organizing, processing and serving web assets is related to a lot of technical considerations and settings.
This document helps to understand how WUIC organizes its configuration points to address those several issues. 

### Overview

<img src="http://wuic.github.io/wiki-images/Config.jpg" alt="standard"/>

### Key components

The central component used inside WUIC is the [Context](http://wuic.github.io/apidocs/com/github/wuic/Context.html). It knows:
- How statics are organized (nuts inside heaps)
- How statics are processed (workflows)

It's built thanks to a [ContextBuilder](http://wuic.github.io/apidocs/com/github/wuic/ContextBuilder.html). This builder could be configured with several [ContextBuilderConfigurator](http://wuic.github.io/apidocs/com/github/wuic/ContextBuilderConfigurator.html). The 'wuic.xml' file is for instance read by a [ContextBuilderConfigurator](http://wuic.github.io/apidocs/com/github/wuic/ContextBuilderConfigurator.html).

Building the context is automated and managed transparently by the [WuicFacade](http://wuic.github.io/apidocs/com/github/wuic/WuicFacade.html). Its state also contains additional information regarding how the process result is served to client. The facade could be built with a [WuicFacadeBuilder](http://wuic.github.io/apidocs/com/github/wuic/WuicFacadeBuilder.html). The 'web.xml' can declare several facade settings to let a [ContextListener](http://wuic.github.io/apidocs/com/github/wuic/jee/WuicServletContextListener.html) bootstrap WUIC.

### Conclusion

You can delegate facade instantiation to a servlet listener in your web.xml and configure the underlying WUIC context with a 'wuic.xml' file. You can also complete or replace configuration with Java Config. Take a look at the different API references to see details.