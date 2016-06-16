### Content
[Inversion of control](#ioc)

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
autowiring mode | This is used to inject the dependencies and will be discussed in next chapters.
lazy-initialization mode | A lazy-initialized bean tells the IoC container to create a bean instance when it is first requested, rather than at startup.
init-method | A callback method with void no argument signature that is to be called just after all necessary properties on the bean have been set by the container. 
destroy-method | A callback method with void no argument signature that is to be used when the container containing the bean is destroyed.

### Aspect-oriented programming framework

It modularizes cross-cutting concerns in aspects. The Spring AOP framework is proxy pattern-based, and is configured at run time. This removes the need for a compilation step or load-time weaving. On the other hand, interception only allows for public method-execution on existing objects at a join point.

Data access framework

Transaction management framework

Model–view–controller framework

Convention-over-configuration rapid application development
