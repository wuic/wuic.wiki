<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Logging

#### Common loggers

WUIC uses `slf4j` as logging facade, which allows you to plug any supported logger behind the scene. All log levels are used by the library:
- `DEBUG` logs are very verbose and should be activated only for debug purpose
- `INFO` should be activated when you want to make sure that WUIC is active
- `WARN` logs detect something you should not expect, while they don't mean the static won't be delievred to the client, hey should be always activated
- `ERROR` logs mean that WUIC won't deliver the statics successfully.

#### Special loggers

In addition WUIC provides special loggers using `TRACE` level:
- `com.github.wuic.Logging.TIMER` will log all measured amount of time taken by process executions
- `com.github.wuic.Logging.POLLING` will log all polling operations when you monitor nuts or configuration file

As an example, a configuration with `spring-boot` could be:

    logging.level.com.github.wuic.Logging.TIMER: TRACE
    logging.level.com.github.wuic.Logging.POLLING: TRACE