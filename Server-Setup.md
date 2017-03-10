## Server Setup

### General Setup
* Install software to /app
* Extract to /app directory
* Use symbolic links to create standard names to each directory

**Directories**  
	`apache-tomcat-8.0.41`  
	`jdk1.8.0_121`  
	`mysql-5.7.17-linux-glibc2.5-x86_64`  
  
**Links**  
	`jdk -> jdk1.8.0_121`  
	`mysql -> mysql-5.7.17-linux-glibc2.5-x86_64`  
	`tomcat -> apache-tomcat-8.0.41`  

### JDK
  
Upload and extract to /app  
  
### Tomcat
  
Upload and extract to /app  
  
### MySQL
  
Upload and extract to /app  
  
**Create Database**  
	`(Login as mysql)`  
	`cd /app/mysql`  
	`bin/mysqld --initialize`  
	`bin/mysql_ssl_rsa_setup`  

