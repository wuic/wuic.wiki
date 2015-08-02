<b style="color:red">THE DOCUMENTATION IS NOW UP TO DATE [HERE](http://wuic.github.io/wuic-documentation.html)</b>

### Spring resource handling

Spring 4.1 exposes a [pluggable API](http://spring.io/blog/2014/07/24/spring-framework-4-1-handling-static-web-resources) allowing to specify custom web resources resolution and transformation. WUIC provides an extension that comes with:
- a [PathResourceResolver](http://docs.spring.io/spring-framework/docs/4.1.0.RC2/javadoc-api/org/springframework/web/servlet/resource/PathResourceResolver.html) that process your workflow and wraps the resulting nut in a spring resource.
- a [VersionStrategy](http://docs.spring.io/spring-framework/docs/4.1.0.RC2/javadoc-api/org/springframework/web/servlet/resource/VersionStrategy.html) to build public URLs with WUIC which includes in the URL a CRC32 content based hash or the last-modified timestamp regarding your [DAO configuration](https://github.com/wuic/wuic/wiki/Data-Access-Object)

### Maven dependency

First you need to add to your pom.xml the maven dependency:
```xml
    <dependency>
        <groupId>com.github.wuic.extensions</groupId>
        <artifactId>wuic-spring</artifactId>
        <version>${wuic.version}</version>
    </dependency>
```

### Integrate WUIC resolvers

Spring offers an easy way to configure resource handling with Java Config.

First, declare your @Configuration class as usual.

```java
@Configuration
@EnableWebMvc
public class MyWebConfig extends WebMvcConfigurerAdapter {

}
```

Then create the WuicFacade to expose it as a bean in the ApplicationContext.

```java
    @Autowired
    private ApplicationContext applicationContext;

    @Bean
    public WuicFacade wuicFacade() throws WuicException {
        return WuicFacade.newInstance(RESOURCES_CONTEXT_PATH, getClass().getResource("/wuic.xml"), Boolean.TRUE);
    }
```

Finally, just use the handy WuicHandlerMapping to inject to spring a bean handling resources with WUIC. Core resolvers are WuicPathResourceResolver and WuicVersionStrategy, but you can create additional implementations.

```java
@Bean
    public SimpleUrlHandlerMapping handleWuicResources(final ServletContext servletContext,
                                                       final ResourceUrlProvider resourceUrlProvider,
                                                       final WuicFacade wuicFacade) {
        final ResourceResolver versionResourceResolver = new VersionResourceResolver().addVersionStrategy(new WuicVersionStrategy(), "/**/*");
        final ResourceResolver pathResourceResolver = new WuicPathResourceResolver(applicationContext.getBean(WuicFacade.class));
        return new WuicHandlerMapping(applicationContext,
                servletContext,
                resourceUrlProvider,
                wuicFacade,
                Arrays.asList(versionResourceResolver, pathResourceResolver),
                Collections.<ResourceTransformer>emptyList());
    }
```
 
You can also override addResourceHandlers method to configure esolvers/transformers outside WUIC.
```java
    @Override
    public void addResourceHandlers(final ResourceHandlerRegistry registry) {
        final ResourceResolver myResolver = ...,
        registry.addResourceHandler("/other/**")
                .resourceChain(true)
                .addResolver(myResolver);
    }
```

### Full sample

A full sample is available [here](https://github.com/wuic/wuic-samples/tree/wuic-0.5.x-snapshot/spring-sample). In addition, it shows how you can mix built-in spring resolvers with WUIC and how to handle public URLs with Thymeleaf.