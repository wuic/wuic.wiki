<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

If the version appears explicitly, it means that WUIC has been tested under it. Otherwise, the version has not been tested yet.

<table>
  <tr>
    <td><b>Servlet Container</b></td>
    <td>Jetty</td>
    <td>Tomcat</td>
    <td>Glassfish</td>
    <td>JBoss</td>
    <td>Weblogic</td>
    <td>Undertow</td>
    <td>Wildfly</td>
  </tr>
  <tr>
    <td><b>Version -2</b></td>
    <td></td>
    <td></td>
    <td></td>
    <td>5.1</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td><b>Version -1</b></td>
    <td>8</td>
    <td>6</td>
    <td></td>
    <td></td>
    <td></td>
    <td>1.1(<a href="https://github.com/wuic/wuic/wiki/List-of-supported-servers#wiki-undertow">*</a>)</td>
    <td></td>
  </tr>
  <tr>
    <td><b>Last version</b></td>
    <td></td>
    <td>7</td>
    <td></td>
    <td>7</td>
    <td></td>
    <td>1.2</td>
    <td>8.2</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>OS</b></td>
    <td>Windows</td>
    <td>CentOS</td>
  </tr>
  <tr>
    <td><b>Version -1</b></td>
    <td>7</td>
    <td></td>
  </tr>
  <tr>
    <td><b>Last version</b></td>
    <td></td>
    <td>6</td>
  </tr>
</table>

### Undertow

Because of [UNDERTOW-268](https://issues.jboss.org/browse/UNDERTOW-268) issue, WUIC's servlet filter will fails if you deploy it on Undertow 1.0 (which is the default HTTP server in Wildfly 8.0 and 8.1).

A workaround exist: create a filter that force the mime type on resources filtered by WUIC. For instance:

```java
/**
 * Workaround for https://issues.jboss.org/browse/UNDERTOW-268 issue.
 */
public class MimeTypeFilter implements Filter {

    /**
     * {@inheritDoc}
     */
    @Override
    public void init(final FilterConfig filterConfig) throws ServletException {
    }

    /**
     * {@inheritDoc}
     */
    @Override
    public void doFilter(final ServletRequest servletRequest,
                         final ServletResponse servletResponse,
                         final FilterChain filterChain)
            throws IOException, ServletException {
        filterChain.doFilter(servletRequest, servletResponse);
        servletResponse.setContentType("text/html");
    }

    /**
     * {@inheritDoc}
     */
    @Override
    public void destroy() {
    }
}
```

Moreover, any attempt to use a RequestDispatcher outside the HTTP request/response lifecycle and/or in another thread will fail. This lead to the following limitations when you use the RequestDispatcherNutDao, which is the default DAO in the HtmlParserFilter:
- Warmup strategy must be set to NONE (default setting)
- Version number must be computed synchronously (done asynchronously by default)
- Nut polling must be disabled (default setting)
- Cache engines must disable best effort (default setting)

Considering those points, you should be ok if you configure your wuic.xml like this when you use RequestDispatcherNutDao:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<wuic>
    <nut-dao-builders>
        <nut-dao-builder id="wuicDefaultRequestDispatcherNutDaoBuilder" type="RequestDispatcherNutDaoBuilder">
            <properties>
                <property key="c.g.wuic.computeVersionAsynchronously">false</property>
            </properties>
        </nut-dao-builder>
    </nut-dao-builders>

    <engine-builders>
        <engine-builder id="wuicDefaultMemoryMapCacheEngineBuilder" type="MemoryMapCacheEngineBuilder">
            <properties>
                <property key="c.g.wuic.engine.bestEffort">true</property>
            </properties>
        </engine-builder>

        <engine-builder id="wuicDefaultTextAggregatorEngineBuilder" type="TextAggregatorEngineBuilder">
            <properties>
                <property key="c.g.wuic.computeVersionAsynchronously">false</property>
            </properties>
        </engine-builder>
    </engine-builders>
</wuic>
```