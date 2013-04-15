When a group of files needs to be parsed, WUIC uses an Engine to do its work. An engine provides a parse-method taking in parameter a list of resources. Each engine bases its behavior on the group's configuration defined in the wuic.xml which is parsed. Especially, it checks in the configuration if it should do anything or not.

Mainly, WUIC uses a composite engine based on 3 kinds of engines :
* Caching
* Compression
* Aggregation

The composite engine organizes them in a chain of responsibility like this :
![engines](https://raw.github.com/gdrouet/wuic/gh-pages/wiki-images/Engines.PNG)

If the configuration tells the engine to not parse the resources, it simply calls the next engine. Otherwise, it parses the resources before calling the next engine.

First of all, the caching engine checks if the group has been already parsed and if the result of the operation is already in the cache. If nothing is in the cache or if caching is disabled, the compression engine is called. Finally, the aggregation engine completes the parsing operation and returns the final result.