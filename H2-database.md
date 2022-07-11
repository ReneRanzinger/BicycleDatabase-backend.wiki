H2 is an in memory database that does not need an own database backend and port. However, data in the database will be lost once the application stops. Therefore its not suited to persist information. To add an H2 database to your application do the following:

* Add dependency to your _pom.xml_
```
<dependency>
  <groupId>com.h2database</groupId>
  <artifactId>h2</artifactId>
  <scope>runtime</scope>
</dependency> 
```
* To see the SQL statements in the console add to the _application.properties_ file:

`spring.jpa.show-sql=true`
* To access a webbased interface (e.g., at http://localhost:8080/h2-terminal/) to explore the H2 database at runtime add the following lines to the _application.properties_ file to access 
```
spring.h2.console.enabled=true
spring.h2.console.path=/h2-terminal
```