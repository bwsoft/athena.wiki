### Content
* [Inversion of control](#ioc)
* [Event handling] (#event)
* [MVC] (#mvc)

See also
* [Spring framework wiki] (https://en.wikipedia.org/wiki/Spring_Framework)
* [Spring tutorial] (http://www.tutorialspoint.com/spring/)

<a name="ioc"/>
### Inversion of control container (dependency injection)

Central to the Spring Framework is its inversion of control (IoC) container, which provides a consistent means of configuring and managing Java objects using reflection. The container is responsible for **managing object lifecycles** of specific objects: creating these objects, calling their initialization methods, and configuring these objects by wiring them together.

Objects can be obtained by means of either dependency lookup or dependency injection.[12] Dependency lookup is a pattern where a caller asks the container object for an object with a specific name or of a specific type.

The most commonly used ApplicationContext implementations are:

* FileSystemXmlApplicationContext: This container loads the definitions of the beans from an XML file. Here you need to provide the full path of the XML bean configuration file to the constructor.
* ClassPathXmlApplicationContext This container loads the definitions of the beans from an XML file. Here you do not need to provide the full path of the XML file but you need to set CLASSPATH properly because this container will look bean configuration XML file in CLASSPATH.
* WebXmlApplicationContext: This container loads the XML file with definitions of all beans from within a web application.

See [sample bean configuration] (https://github.com/bwsoft/athena/blob/master/athena/src/main/resources/spring-nio-config.xml) and [sample usage] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/SpringMain.java).

The bean definition contains the information called configuration metadata which is needed for the container to know the followings:

* How to create a bean
* Bean's lifecycle details
* Bean's dependencies

All the above configuration metadata translates into a set of the following properties that make up each bean definition.

Properties | Description
----------- | -----------
class | This attribute is mandatory and specify the bean class to be used to create the bean.
name | This attribute specifies the bean identifier uniquely. In XML-based configuration metadata, you use the id and/or name attributes to specify the bean identifier(s).
scope | Singleton (default), prototype - creates new bean instance of the object every time a request for that specific bean is made, request - scope of the bean to HTTPRequest only, session - scope of the bean to a HTTP session, global-session - scope to a global HTTP session.
constructor-arg | Use ref based `<constructor-arg ref="bean1"/>  <constructor-arg ref="bean2"/>`; use type based `<constructor-arg type="int" value="2001"/> <constructor-arg type="java.lang.String" value="Zara"/>`; use index based `<constructor-arg index="0" value="2001"/> <constructor-arg index="1" value="Zara"/>`
properties | `<property name="message1" value="Hello World!"/>` or use ref base `<property name="spouse" ref="beanName"/>` or define an inner bean whose scope is within the scope of the declared bean, `<property name="target"> <bean id="innerBean" class="..."/> </property>`
autowire | no - default; byName - omit any bean reference configuration that is name base, byType, constructor, autodetect - Spring first tries to wire using autowire by constructor, if it does not work, Spring tries to autowire by byType.
lazy-initialization mode | A lazy-initialized bean tells the IoC container to create a bean instance when it is first requested, rather than at startup.
init-method | A callback method with void no argument signature that is to be called just after all necessary properties on the bean have been set by the container. 
destroy-method | A callback method with void no argument signature that is to be used when the container containing the bean is destroyed.

**Injecting Collection**

```
      <!-- results in a setAddressList(java.util.List) call -->
      <property name="addressList">
         <list>
            <value>INDIA</value>
            <value>Pakistan</value>
            <value>USA</value>
            <ref bean="beanName"/>
         </list>
      </property>

      <!-- results in a setAddressSet(java.util.Set) call -->
      <property name="addressSet">
         <set>
            <value>INDIA</value>
            <value>Pakistan</value>
            <value>USA</value>
            <ref bean="beanName"/>
        </set>
      </property>

      <!-- results in a setAddressMap(java.util.Map) call -->
      <property name="addressMap">
         <map>
            <entry key="1" value="INDIA"/>
            <entry key="2" value="Pakistan"/>
            <entry key="3" value="USA"/>
            <entry key="4" value-ref="beanName"/>
         </map>
      </property>
      
      <!-- results in a setAddressProp(java.util.Properties) call -->
      <property name="addressProp">
         <props>
            <prop key="one">INDIA</prop>
            <prop key="two">Pakistan</prop>
            <prop key="three">USA</prop>
            <prop key="four">USA</prop>
         </props>
      </property>
```

**Annotation Based Configuration**

The **@Required** annotation applies to _bean property setter methods_ and it indicates that the affected bean property must be populated in XML configuration file at configuration time otherwise the container throws a BeanInitializationException exception.

The @Auotwired can be on setter method to get rid off `<property/>` specification, it can be on the property field of a class to get rid off setter method, or it can be on constructor to get rid off `<construct-arg/>`. By default, @Autowired implies the dependency is required. Otherwise one has to use `@Autowired(required=false)`.

The @Qualifier can be used along with @Autowired to remove confusion. @Qualifier("beanName") will force the @Autowired of the setter method, property, or constructor to use the specified bean.

The @PostConstruct and @PreDestroy to indicate the init and destroy-method. 

<a name="event"/>
### Event Handling 

Handling an event by creating a bean that implements org.springframework.context.ApplicationListener<AnEventType>. The spring event types are ContextRefreshedEvent, ContextStartedEvent, ContextStoppedEvent, ContextClosedEvent, RequestHandledEvent.

To create a customer event,

1. Create the customer event by extending org.springframework.context.ApplicationEvent.
1. Create a bean of customer event handler by implementing org.springframework.context.ApplicationListener.
1. Create a publisher of the customer event by implementing org.springframework.context.ApplicationEventPublisherAware.
1. Publish event to trigger the customer event by invoking the publisher's publish() method.

### Aspect-oriented programming framework

It modularizes cross-cutting concerns in aspects. The Spring AOP framework is proxy pattern-based, and is configured at run time. This removes the need for a compilation step or load-time weaving. On the other hand, interception only allows for public method-execution on existing objects at a join point.

Data access framework

Transaction management framework

<a name="mvc"/>
### Model–view–controller framework

Convention-over-configuration rapid application development
