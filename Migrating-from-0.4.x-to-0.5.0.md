### Changelog

WUIC v0.5.0 introduces major changes comparing to the previous version: https://github.com/wuic/wuic/issues?q=is%3Aissue+label%3A0.5.0+is%3Aclosed

This guide describes the key changes that will help you to upgrade your configuration.

### Activating extensions

Before 0.5.0, it was required to specify the third party dependency (EhCache, YUICompressor, etc). Now, this is a transitive dependency hidden by an artifact of the "com.github.wuic.extensions" group. Take a look at maven central to see all the extensions you can activate: http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.github.wuic.extensions%22

### New extensions

New extensions are available (spring, HTMLCompressor), check the tutorials to see new improvements you can bring to your application with WUIC.

### wuic.xml syntax

Setting in the DAO has been renamed from "c.g.wuic.dao.pollingInterleave" to "c.g.wuic.dao.pollingInterval". Check those pages to see if configuration keys are up to date:

* https://github.com/wuic/wuic/wiki/Data-Access-Object
* https://github.com/wuic/wuic/wiki/Engine-configuration

### Servlet 3 support and filter improvements

HTML filter feature has been deeply improved and now support more integration use cases. Check if this new version meets your requirements.
