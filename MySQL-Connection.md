## Setup Tomcat - Database Connection

### MySQL driver  
>     Add MySql connector .jar to CATALINA_HOME/lib
  
### CATALINA_HOME/conf/context.xml  
>     <Resource name="jdbc/facerServerDB" auth="Container" type="javax.sql.DataSource"
>                  maxTotal="100" maxIdle="30" maxWaitMillis="10000"
>                  username="root" password="password" driverClassName="com.mysql.jdbc.Driver"
>                  url="jdbc:mysql://localhost:3306/facer" />
   
  
### persistence.xml  
>     <?xml version="1.0" encoding="UTF-8"?>
>     <persistence version="2.1" xmlns="http://xmlns.jcp.org/xml/ns/persistence"
>      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
>      xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence
>      http://xmlns.jcp.org/xml/ns/persistence/persistence_2_1.xsd">
>     	<persistence-unit name="facerServer" transaction-type="RESOURCE_LOCAL">
>     		<provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>
>     		<non-jta-data-source>java:comp/env/jdbc/facerServerDB</non-jta-data-source>
>     		<class>com.facerServer.model.Incident</class>
>     		<class>com.facerServer.model.StdApplication</class>
>     		<class>com.facerServer.model.StdComponent</class>
>     		<class>com.facerServer.model.StdIncidentType</class>
>     		<class>com.facerServer.model.StdSeverity</class>
>     		<class>com.facerServer.model.StdStatus</class>
>     		<class>com.facerServer.model.UserLogin</class>
>     	</persistence-unit>
>     </persistence>
