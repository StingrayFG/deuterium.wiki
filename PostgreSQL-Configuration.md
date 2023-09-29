In this article we are going to create the database to store data about the uploaded files. 

There is no need in creating tables manually, they will be automatically created by prisma. 

# Creating a local database
## Linux
Make sure that postgres service is running using
```
systemctl status postgres
```
If it is disabled, start it with:
```
systemctl start postgres
```
Change user:
```
su - postgres
```
Log in using the connection string:
```
psql postgresql://user:password@localhost:5432 
```
Create the database:
```
createdb "deuterium-db"
```

## Windows
cd to where psql.exe is located. Command with the default location for versions 15.x is given as an example:
```
cd 'C:\Program Files\PostgreSQL\15\bin\'
```
Log in using the connection string:
```
.\psql postgresql://user:password@localhost:5432 
```
Create the database:
```
create database "deuterium-db";
```







