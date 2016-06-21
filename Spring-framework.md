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

The Spring Web model-view-controller (MVC) framework is designed around a DispatcherServlet, org.springframework.web.servlet.DispatcherServlet, that handles all the HTTP requests and responses.

![Spring MVC Architecture](https://github.com/bwsoft/athena/blob/master/Documents/spring_dispatcherservlet.png)

Following is the sequence of events corresponding to an incoming HTTP request to DispatcherServlet:

* After receiving an HTTP request, DispatcherServlet consults the HandlerMapping to call the appropriate Controller.
* The Controller takes the request and calls the appropriate service methods based on used GET or POST method. The service method will set model data based on defined business logic and **returns view name** or "redirect:viewname", in case of a redirect, to the DispatcherServlet.
* The DispatcherServlet will take help from ViewResolver to pickup the defined view for the request.
* Once view is finalized, The DispatcherServlet passes the model data to the view which is finally rendered on the browser.

All the above mentioned components ie. HandlerMapping, Controller and ViewResolver are parts of WebApplicationContext which is an extension of the plain ApplicationContext with some extra features necessary for web applications.

This servlet is defined in the web.xml that is at WebContent/WEB-INF

```
   <servlet>
      <servlet-name>HelloWeb</servlet-name>
      <servlet-class>
         org.springframework.web.servlet.DispatcherServlet
      </servlet-class>
      <load-on-startup>1</load-on-startup>
   </servlet>
```

The DispatcherServlet uses spring WebApplicationContext. The context, be default, is defined at servletName-servlet.xml at WebContent/WEB-INF. To alter the default name, one can define the following in the web.xml

```
<context-param>
   <param-name>contextConfigLocation</param-name>
   <param-value>/WEB-INF/HelloWeb-servlet.xml</param-value>
</context-param>

<listener>
   <listener-class>
      org.springframework.web.context.ContextLoaderListener
   </listener-class>
</listener>
```

In the servletName-servlet.xml, load necessary beans or define annotation based lookup.

```
<beans xmlns="http://www.springframework.org/schema/beans"
   xmlns:context="http://www.springframework.org/schema/context"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
   xsi:schemaLocation="
   http://www.springframework.org/schema/beans     
   http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
   http://www.springframework.org/schema/context 
   http://www.springframework.org/schema/context/spring-context-3.0.xsd">

   <!-- activate spring MVC annotation -->
   <context:component-scan base-package="com.tutorialspoint" />

   <bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
      <property name="prefix" value="/WEB-INF/jsp/" />
      <property name="suffix" value=".jsp" />
   </bean>

</beans>
```

One can also initialize the DispatcherServlet to use org.springframework.web.context.support.AnnotationConfigWebApplicationContext. See [web.xml] (https://github.com/bwsoft/athena/blob/master/springmvc/src/main/webapp/WEB-INF/web.xml). Everything will be spring annotation based and no need for spring xml. The maven project is generated by selecting [spring-mvc-archetype] (http://www.codejava.net/frameworks/spring/creating-a-spring-mvc-project-using-maven-and-eclipse-in-one-minute). To run the project, right click on your application and use Export > WAR File option and save your xxx.war file in Tomcat's webapps folder.

**Design a controller**

DispatcherServlet delegates the request to the controllers to execute the functionality specific to it. The @Controller annotation indicates that a particular class serves the role of a controller. The @RequestMapping annotation is used to map a URL to either an entire class if defined in front of the class definition or a particular handler method if defined in the value parameter of a @RequestMapping.

**Creating JSP Views**

Spring MVC supports many types of views for different presentation technologies. These include - JSPs, HTML, PDF, Excel worksheets, XML, Velocity templates, XSLT, JSON, Atom and RSS feeds, JasperReports etc. 

**Basic form handling in Spring**

One can use the [Spring form tag] (https://github.com/bwsoft/athena/blob/master/springmvc/src/main/webapp/WEB-INF/views/employeeHome.jsp), to bind a spring modelAttribbute to a form. See [Basic Forms with Spring](http://www.baeldung.com/spring-mvc-form-tutorial) and also [the controller sample] (https://github.com/bwsoft/athena/blob/master/springmvc/src/main/java/com/bwsoft/demo/springmvc/controller/EmployeeController.java).

Convention-over-configuration rapid application development
