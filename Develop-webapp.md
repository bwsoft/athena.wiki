See sample project [storelocator] (https://github.com/bwsoft/athena/tree/master/storelocator). It uses XML based spring MVC and google map API to locate stores nearby. 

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