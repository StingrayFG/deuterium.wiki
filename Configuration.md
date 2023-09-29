# Configuration

Before proceeding further make sure you have read the requirements page!

## Getting started

Create the project folder and cd to it:
```
cd ~
mkdir deuterium-proj
cd deuterium-proj
```

Clone repositories:
``` 
git clone https://github.com/StingrayFG/deuterium.git
git clone https://github.com/StingrayFG/deuterium-ui.git 
```

If you want to start the application in the development mode

## Setting up for the development environment

### deuterium-ui 
Create a .env file in the ./deuterium-ui directory
```
NEXT_PUBLIC_BACKEND_URL=http://localhost:4000 # Used to access the backend
NEXT_PUBLIC_PORT=3000 # Port the frontend is going to run on
NEXT_PUBLIC_DOMAIN=http://localhost:3000 # Used for the file links generation
```

### deuterium-ui 
Create a .env file in the ./deuterium-ui directory
```
DATABASE_URL=postgresql://user:password@localhost:5432/deuterium-db # Connection string, user and password have to be replaced.
PORT=4000 # Port the backend is going to run on
```

### psql
Set up psql according to https://github.com/StingrayFG/deuterium/wiki/PostgreSQL-configuration


## Production environment



