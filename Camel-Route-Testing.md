# Camel Route Testing

Camel routes can be tested in muliple ways. Usually we run them with a Spring context defined like this

```
@RunWith(CamelSpringJUnit4ClassRunner.class)
@BootstrapWith(CamelTestContextBootstrapper.class)
@UseAdviceWith(value)
@ContextConfiguration(loader = AnnotationConfigContextLoader.class,
                      classes = { Test.ContextConfig.class })
@DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_EACH_TEST_METHOD)
public class Test {

    @Configuration
    @Import({ ... })
    @PropertySource({"classpath:..."})
    public static class ContextConfig extends CamelConfiguration {
        @Override
        public void setupCamelContext(CamelContext camelContext) throws Exception {
            super.setupCamelContext(camelContext);
            ...
        }

        @Override
        public List<RouteBuilder> routes() {
            final List<RouteBuilder> list = new ArrayList<>();
            list.add(new TestRoute());
            return list;
        }
    }

    @Resource
    private ModelCamelContext context;

    ...
}
```

The endpoints can be either injected using

```
@EndpointInject(uri = "mock:result")
private MockEndpoint resultEndpoint;
```

or within the a method

```
MockEndpoint resultEndpoint = context.getEndpoint("mock:result", MockEndpoint.class);
```

The Camel context object also allwos to create a ProducerTemplate to send data to the routes to test:

```
ProducerTemplate template = context.createTemplate("direct:start");
Map<String, Object> headers = new HashMap<>();
...
template.sendBodyAndHeaders("Test Message", headers);
```

Instead of using annotations to define a Spring-based Camel route test, Camel also provides `SpringTestSupport` and `CamelSpringTestSupport` which can be extended directly. The already define inheritable `context` and `template` properties but require also some slightly different configuration. Instead of providing a `@ContextConfiguration` annotation inheriting from `SpringTestSupport` requires the addition of the following method:

```
@Override
protected AbstractApplicationContext createApplicationContext() {
    return new AnnotationConfigApplicationContext(ContextConfig.class);
}
```

which initializes the Spring context. Also the `@UseAdviceWith` annotation has to be replaced with a

```
@Override
public boolean isUseAdviceWith() {
    return true;
}
```

method declaration. While both methods behave similar in their setup, the latter one can't be used with Spring Test listenern though which is necessary to automatically start up and initialize a MySQL/MariaDB test database. Therefore the latter approach is not recommended anymore.

## Advicing routes

Camel provides the possibility to change a route. Here new elements can be added, existing one removed or replaced with new ones or certain from(...) definitions replaced with new ones to simplify invocation. One neat trick is to intercept certain route invocations (`.to(...)`, ...) and skip the message send to the original endpoint but instead send it to a mocked one. However, certain things may be done in multiple ways. A route definition like

```
from("seda:a").routeId("test").to("seda:b").id("B");
```

may be tested in two ways:

```
ProducerTemplate template = context.createTemplate("direct:start");
MockEndpoint resultEndpoint = context.getEndpoint("mock:result", MockEndpoint.class);
context.getRouteDefinition("test").adviceWith(context, new AdviceWithRouteBuilder(() -> {
    replaceFromWith("direct:start");
    interceptSendToEndpoint("seda:b").skipSendToOriginalendpoint().to("mock:result");
});
context.start();
resultEndpoint.expectedMessageCount(1);
template.sendBody("Test Message");
resultEndpoint.assertIsSatisfied();
assertThat(resultEndpoint.getExchanges().get(0).getIn().getBody(String.class), is(equalTo("Test Message")));
```

or by adding a further route to the end of the route definitions:

```
@Override
public List<RouteBuilder> routes() {
    final List<RouteBuilder> list = new ArrayList<>();
    list.add(new TestRoute());
    list.add(new RouteBuilder(() -> {
        from("seda:b").to("mock:result");
    }
    return list;
}

ProducerTemplate template = context.createTemplate("seda:a");
MockEndpoint resultEndpoint = context.getEndpoint("mock:result", MockEndpoint.class);
resultEndpoint.expectedMessageCount(1);
template.sendBody("Test Message");
resultEndpoint.assertIsSatisfied();
assertThat(resultEndpoint.getExchanges().get(0).getIn().getBody(String.class), is(equalTo("Test Message")));
```

Advicing routes is necessary if an existing route should be modified. For simple route-bends where the output should be sent to a different endpoint usually appending a further route to the list of routes is sufficient. In plenty of cases where a route was modified using adviceWith it is necessary to also set the DirtiesContext to `AFTER_EACH_TEST_METHOD` as otherwise the route will be weaved on every test method execution which may invoke a certain endpoint multiple times (as it was added for each invocation in worst case)
