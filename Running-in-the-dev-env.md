# Creating .env files
## deuterium-ui 
Create a .env file in the ./deuterium-ui directory
```
NEXT_PUBLIC_BACKEND_URL=http://localhost:4000 # Used to access the backend.
NEXT_PUBLIC_PORT=3000 # Port the frontend is going to run on.
NEXT_PUBLIC_DOMAIN=http://localhost:3000 # Used for the links generation.
```

## deuterium-ui 
Create a .env file in the ./deuterium-ui directory
```
DATABASE_URL=postgresql://user:password@localhost:5432/deuterium-db # Connection string. Replace user, password, and url with the ones you use.
PORT=4000 # Port the backend is going to run on.
```

# PostgreSQL
Set up the local PostgreSQL database according to https://github.com/StingrayFG/deuterium/wiki/PostgreSQL-configuration#creating-a-local-database.