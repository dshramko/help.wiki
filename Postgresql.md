# Postgresql

**_create user and database (Ubuntu)_**

$ sudo -u postgres psql  
postgres=# CREATE USER "username" WITH PASSWORD "password";  
postgres=# CREATE database dbname  
postgres=# GRANT ALL PRIVILEGES ON DATABASE "dbname" to username;  
postgres=# \q  
