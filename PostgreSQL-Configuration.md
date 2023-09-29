In this, article we are going to create the database to store data about the uploaded files. 

We only need to create the database manually, tables will be automatically created by prisma. 

# Creating the local database for the development environment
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
psql postgresql://USER:PASSWORD@URL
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
.\psql postgresql://USER:PASSWORD@URL/
```
Create the database:
```
create database "deuterium-db";
```

# Creating the database inside a docker container
Get the list of local docker images:
```
docker images
```
Find the postgres image's id. Use it to bash into the container:
```
docker exec -it CONTAINER_ID bash
```
Change user:
```
su - postgres
```
Create the database:
```
createdb "deuterium-db"
```







