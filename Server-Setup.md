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
  
(Login as mysql)  
  
**Add to profile**  
export PATH=$PATH:/usr/local/mysql/bin  
export MYSQL_HOME=/app/mysql/mysql-files  
  
**Create database file location**
cd /app/mysql  
mkdir mysql-files  
  
**Database Setup**  
bin/mysqld --initialize --datadir=/app/mysql/mysql-files  
  (Record root password displayed by script)    

bin/mysql_ssl_rsa_setup --datadir=/app/mysql/mysql-files  
  
**Create my.cnf file**  
vi /app/mysql/mysql-files/my.cnf  
  
> 		[client]
> 		port = 3306
> 		socket = /app/mysql/mysql-files//mysql.sock
> 		
> 		[mysqld]
> 		# Basic Settings
> 		basedir = /app/mysql
> 		datadir = /app/mysql/mysql-files
> 		port = 3306
> 		socket = /app/mysql/mysql-files/mysql.sock
> 		pid-file = /app/mysql/mysql-files/mysql.pid
> 		
> 		[mysqld_safe]
> 		log-error=/app/mysql/mysql-files/mysql.log
> 		pid-file = /app/mysql/mysql-files/mysql.pid
  
**How To - Start/Stop Database**  
Start:  
>  cd /app/mysql
>  bin/mysqld_safe &
  
Stop:  
> cd /app/mysql
> support-files/mysql.server stop

**Change root password**  
  
set password for root@localhost = PASSWORD('newpassword');  
  
**Auto Login to MySQL**  
vi .my.cnf in $HOME
  
>	[client]
>	user=root
>	password=newpassword
  
**Setup new database**  
  
create database facer;  
use facer;  
  
**New User Setup** 
>	CREATE USER 'gregg'@'10.222.%.%' IDENTIFIED BY 'password';
>	GRANT ALL PRIVILEGES ON *.* TO 'gregg'@'10.222.%.%' WITH GRANT OPTION;
>	FLUSH PRIVILEGES;
>	
>	CREATE USER 'ivanp'@'10.222.%.%' IDENTIFIED BY 'password';
>	GRANT ALL PRIVILEGES ON *.* TO 'gregg'@'10.222.%.%' WITH GRANT OPTION;
>	FLUSH PRIVILEGES;
>	
>	CREATE USER 'facerServer_user'@'dr21apl53.cityofchicago.org' IDENTIFIED BY 'password';
>	GRANT SELECT ON facer.EMAIL TO 'facerServer_user'@'dr21apl53.cityofchicago.org';
>	FLUSH PRIVILEGES;
>	
>	CREATE USER 'readonly'@'10.222.%.%' IDENTIFIED BY 'readonly';
>	GRANT SELECT ON *.* TO 'readonly'@'10.222.%.%';
>	FLUSH PRIVILEGES;
