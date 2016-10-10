See sample project [storelocator] (https://github.com/bwsoft/athena/tree/master/storelocator). It uses XML based spring MVC and google map API to locate stores nearby. 

### Set up a Project with SpringMVC Enabled

#### Step 1: Use eclipse to create a mvn project, select archetype to be web app.
#### Step 2: Modify the pom.xml to contain spring MVC dependencies.
#### Step 3: Modify the pom.xml to support servlet, jsp, and jstl.
```
    <dependency>
       <groupId>javax.servlet</groupId>
       <artifactId>javax.servlet-api</artifactId>
       <version>3.1.0</version>
    </dependency>

	<dependency>
		<groupId>javax.servlet.jsp</groupId>
		<artifactId>javax.servlet.jsp-api</artifactId>
		<version>2.3.1</version>
		<scope>provided</scope>
	</dependency>

	<!-- jstl for jsp page -->
	<dependency>
		<groupId>jstl</groupId>
		<artifactId>jstl</artifactId>
		<version>1.2</version>
	</dependency>
```
#### Step 4: Manually create folders to meet additional purpose
* src/main/java - to contain java beans
* src/main/webapp/resources/js - to contain javascript
* src/main/webapp/resources/css - to contain stylesheet

#### Step 5: Configure DispatcherServlet in src/main/webapp/WEB-INF/web.xml

Alter web-app and schemaLocation definition to reflect the web-app version one is using
```
<?xml version="1.0" encoding="UTF-8"?>

<!--
   web-app version has to match the version defined in the maven pom. 
 -->
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns="http://java.sun.com/xml/ns/javaee"
         xsi:schemaLocation="http://java.sun.com/xml/ns/javaee
                             http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd" 
version="3.0">
</web-app>
```
If encounter error, "cannot change version of project facet Dynamic Web Module to 3.0" in eclipse, delete and re-import the project based upon the maven. Eclipse creates the web-app based upon 2.x module during the creation of a webapp project. Configurations in the .settings need to be re-created in order for 3.0 module to work.

One can load the context while defining the servlet itself (**WebApplicationContext**)
```
  <servlet>
    <servlet-name>demo</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    <init-param>
      <!-- can only load configuration for WebApplicationContext" -->
      <param-name>contextConfigLocation</param-name>
      <param-value>
                /WEB-INF/spring/demo-servlet.xml
            </param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
  </servlet>

  <!-- Config this servlet to be the default servlet -->
  <servlet-mapping>
    <servlet-name>demo</servlet-name>
    <url-pattern>/</url-pattern>
  </servlet-mapping>
```
rather than (**ApplicationContext**)
```
<context-param>
    <param-name>contextConfigLocation</param-name>
    <!-- a comma separated list or a wild card match -->
    <param-value>/WEB-INF/applicationContext*.xml</param-value>
</context-param>

<listener>
   <!-- Load configurations from context-param into ApplicationContext -->
   <listener-class>
        org.springframework.web.context.ContextLoaderListener
   </listener-class>
</listener> 
```
or can do both together.

Drawback of just using WebApplicationContext is that it will load context only for this particular Spring entry point (DispatcherServlet) where as with above mentioned methods context will be loaded for multiple entry points (Eg. Webservice Servlet, REST servlet etc)

Context loaded by ContextLoaderListener will in fact be a parent context to that loaded specifically for DisplacherServlet . So basically you can load all your business service, data access or repository beans in application context and separate out your controller, view resolver beans to WebApplicationContext.

Based upon the [Java Servlet Specification] (http://download.oracle.com/otndocs/jcp/servlet-3.0-fr-eval-oth-JSpec/), the supported url-pattern in web.xml are:

1. A string beginning with a ‘/’ character and ending with a ‘/*’ suffix is used for path mapping.
1. A string beginning with a ‘*.’ prefix is used as an extension mapping.
1. A string containing only the ’/’ character indicates the "default" servlet of the application. In this case the servlet path is the request URI minus the context path and the path info is null.
1. All other strings are used for exact matches only.

_Caution:_ An index.jsp is accessible if existing in the webapp even if the serverlet is configured as a root servlet, i.e., "/". For security purpose, do not have the index.jsp.

#### Step 6: Config WebApplicationContext by creating a xml in src/main/webapp/WEB-INF
```
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:mvc="http://www.springframework.org/schema/mvc"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="
        http://www.springframework.org/schema/mvc
        http://www.springframework.org/schema/mvc/spring-mvc.xsd
        http://www.springframework.org/schema/beans     
        http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
        http://www.springframework.org/schema/context 
        http://www.springframework.org/schema/context/spring-context-4.3.xsd">

	<mvc:resources mapping="/resources/**" location="/resources/" />
	<mvc:annotation-driven/>

	<context:component-scan base-package="package.path.to.find.controller" />

	<!-- Create view mapping -->
	<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="prefix">
			<value>/WEB-INF/views/</value>
		</property>
		<property name="suffix">
			<value>.jsp</value>
		</property>
	</bean>
</beans>
```
_Caution_: It matches all the sub packages by adding a ".*" to the end of the base-package. It does not scan the controller in the base package anymore. 

#### Step 7: Create one or multiple spring MVC controllers in the base-package specified in the servlet.xml
```
package package.path.to.find.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class SampleController {

	@RequestMapping(value={"/",""})
	public String home() {
		return "home";
	}
}
```
#### Step 8: Create each JSP view in the mapped folder

### Configure MySQL JDBC Resource in Tomcat

This section is about how to set up the JDBC resource in the central server.xml of the tomcat. An application is able to refer to this resource. It hides the authentication detail from an application war.

#### Step 1: Download a MySql JDBC Driver From Maven Central

Download the driver and save it to the "lib" directory of the tomcat.

#### Step 2: Add JDBC resource in the GlobalNamingResources section of the conf/server.xml
```
    <Resource name="jdbc/resource-name"
          auth="Container"
          type="javax.sql.DataSource"
          factory="org.apache.tomcat.jdbc.pool.DataSourceFactory"
          maxActive="5"
          minIdle="5"
          maxWait="5"
          initialSize="5"
          removeAbandonedTimeout="60"
          removeAbandoned="true"
          logAbandoned="true"
          jmxEnabled="true"
          username="xxx"
          password="xxx"
          driverClassName="com.mysql.jdbc.Driver"
          url="jdbc:mysql://localhost:3306/db-name"/>
```
#### Step 3: Create a context.xml at src/main/webapp/META-INF

```
<?xml version="1.0" encoding="UTF-8"?>
<Context path="/storelocator">
	<!--  
	A global context is used in server.xml to protect the sensitive information to be 
	contained in the package. 
	
	When using with Tomcat version 7 or earlier, the context.xml will not be updated automatically
	even if it is changed in the META-INF in the package. It needs to be manually deleted from 
	the deployed directory.
	-->

	<!-- Not needed if this resource is defined in the context.xml -->
	<ResourceLink name="jdbc/local-name" global="jdbc/resource-name" type="javax.sql.DataSource"/>
</Context>
```
#### Step 4: Define resource-ref in web.xml
```
	<resource-ref>
		<description>DB Connection</description>
		<res-ref-name>jdbc/local-name</res-ref-name>
		<res-type>javax.sql.DataSource</res-type>
		<res-auth>Container</res-auth>
	</resource-ref>
```
#### Step 5: Use InitialContext to look up the data source in a bean defined in the servlet xml
```
		Context ctx = new InitialContext();
		Context envCtx = (Context) ctx.lookup("java:comp/env");
		
		DataSource ds = (DataSource) envCtx.lookup("jdbc/local-name");		
		try ( Connection conn = ds.getConnection() )
		{
                }
```
### Handling Exceptions 

#### Step 1: Define Error Handling JSP Pages

Create an ExceptionPage.jsp in the view to handle a particular type of exception.

```
<%@page contentType="text/html" pageEncoding="UTF-8"%>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
   "http://www.w3.org/TR/html4/loose.dtd">

<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        <title>Exception</title>
    </head>
    <body>
        <h1>Exception</h1>
        <p>Exception message: ${exception.exceptionMsg}</p>
    </body>
</html>
```
Create an error.jsp to handle unmapped exceptions. 

#### Step 2: Define a Customized Runtime Exception, mypackage.MyException

```
public class MyException extends RuntimeException{

	private static final long serialVersionUID = -6055571114974566534L;
	private String exceptionMsg;

	public MyException(String exceptionMsg) {
		this.exceptionMsg = exceptionMsg;
	}

	public String getExceptionMsg(){
		return this.exceptionMsg;
	}

	public void setExceptionMsg(String exceptionMsg) {
		this.exceptionMsg = exceptionMsg;
	}
}
```

#### Step 3: Define ExceptionResolver in the Servlet.xml

Map an exception to a JSP page. Unmapped exceptions are handled by the defaultErrorView, error.jsp.

```
	<bean
		class="org.springframework.web.servlet.handler.SimpleMappingExceptionResolver">
		<property name="exceptionMappings">
			<props>
				<prop key="mypackage.MyException">
					ExceptionPage
				</prop>
			</props>
		</property>
		<property name="defaultErrorView" value="error" />
	</bean>
```

#### Step 4: Define ExceptionHandler token to capture a particular type of exception
```
	@RequestMapping(value={"/","","/home"})
	@ExceptionHandler(MyException.class)
	public String aService(ModelMap model) {
           ...
           throw new RentalServiceException("exception message");
           ...
        }
```
 
### Debugging Tomcat Webapp with Eclipse

See also [Debugging Tomcat Webapp with Eclipse] (http://blogs.mulesoft.com/dev/tomcat-tcat-server/debugging-your-tomcat-webapp-with-eclipse/)

* export JPDA_ADDRESS=8001
* start tomcat using "catalina.sh jpda start"
* Create a new "Remote Java Application" in debug configuration in eclipse, specify the webapp as the project. 
* Run debug and switch to the debug perspective
* Set up stop point and trigger the application by accessing the web page
* If needed, download and add Tomcat source code while debugging

### Configure JNDI based resource in Tomcat

Define global JNDI resource in conf/server.xml
```
    <Resource name="jdbc/poc"
          auth="Container"
          type="javax.sql.DataSource"
          factory="org.apache.tomcat.jdbc.pool.DataSourceFactory"
          maxActive="5"
          minIdle="5"
          maxWait="5"
          initialSize="5"
          removeAbandonedTimeout="60"
          removeAbandoned="true"
          logAbandoned="true"
          jmxEnabled="true"
          username="..."
          password="..."
          driverClassName="com.mysql.jdbc.Driver"
          url="jdbc:mysql://localhost:3306/poc"/>
```
Verify the global resource by http://localhost:8080/manager/text/resources[?type=javax.sql.DataSource] where type is optional.

Define the resource link in META-INF/context.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<Context path="/storelocator">
	<!--  
	A global context is used in server.xml to protect the sensitive information to be 
	contained in the package. 
	
	When using with Tomcat version 7 or earlier, the context.xml will not be updated automatically
	even if it is changed in the META-INF in the package. It needs to be manually deleted from 
	the deployed directory.
	-->

	<!-- Not needed if this resource is defined in the context.xml -->
	<ResourceLink name="jdbc/poc" global="jdbc/poc" type="javax.sql.DataSource"/>
</Context>
```
Define resource reference in web.xml
```
	<resource-ref>
		<description>DB Connection</description>
		<res-ref-name>jdbc/poc</res-ref-name>
		<res-type>javax.sql.DataSource</res-type>
		<res-auth>Container</res-auth>
	</resource-ref>
```
Use data source to create JNDI resource
```
		Context ctx = new InitialContext();
		Context envCtx = (Context) ctx.lookup("java:comp/env");
		
		DataSource ds = (DataSource) envCtx.lookup("jdbc/poc");		
		try ( Connection conn = ds.getConnection() )
		{

		}
```
All connections and statements have to be closed to avoid resource leak.