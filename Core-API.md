####<font color="red">This page is the target description of how the core will be deisgned in the v0.4.0 of the project !

The core API defines the classes et interfaces describing the fundamental behavior of WUIC. The main idea of the API is to be built by different ways : XML, IoC, code... 

You can see the class diagram bellow :

![classes](https://raw.github.com/gdrouet/wuic/gh-pages/wiki-images/core-classes.png)

#### com.github.wuic.resource

The resources are the way you can represent all the files you need to treat thanks to WUIC. Wrapping a protocol to use to access them, each WuicResource will the basic element for composing your groups to be treated.

#### com.github.wuic.engine

The engines treat your groups of resources. Each engine has a particular purpose (compression, aggregation, caching) for a particular type of resource (Javascript, CSS, image). 

#### com.github.wuic.request

The resquests are the way you want to chain different engines to treat a group of resources. Each time you execute a request, you can specify a particular configuration according to your need.

#### com.github.wuic.context

The context where WUIC is used. It defines where the engines need to generate their resources and how represent them without having to know any protocol. Basically, WUIC runs in servlet context so the engines write their flows into an HttpServletResponse and will represent their resources in URL. However, you can imagine to represent any other context implementation !

#### com.github.wuic.configuration

How to configure the behavior of an engine ? This package contains the answer.
 