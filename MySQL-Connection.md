### Modify Tomcat configuration file  

**Add Resource for MySQL database**  
cd /app/tomcat  
vi conf/context.xml    
  
>         <!-- Database Connections -->
>        <Resource name="jdbc/facer" auth="Container" type="javax.sql.DataSource"
>                maxTotal="100" maxIdle="30" maxWaitMillis="10000"
>                username="facerServer_user" password="password"
>                driverClassName="com.mysql.jdbc.Driver"
>                url="jdbc:mysql://dr21apl53.cityofchicago.org:8443/facer"/>


