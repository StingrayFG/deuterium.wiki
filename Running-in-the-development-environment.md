In this article we are going to start the deuterium app in the development environment.

# Getting started

**You do not need to configure nginx to run the app in the development environment.**

Create the project root folder and cd to it:
```
cd ~
mkdir deuterium-proj
cd ./deuterium-proj
```

Clone repositories:
``` 
git clone https://github.com/StingrayFG/deuterium.git
git clone https://github.com/StingrayFG/deuterium-ui.git 
```

# Creating required files and folders
## deuterium-ui 
Create a .env file in the ./deuterium-ui directory
```
NEXT_PUBLIC_BACKEND_URL=http://localhost:4000 # Used to access the backend.
NEXT_PUBLIC_PORT=3000 # Port the frontend is going to run on.
NEXT_PUBLIC_DOMAIN=http://localhost:3000 # Used for the links generation.
```

## deuterium
Create a .env file in the ./deuterium directory
```
DATABASE_URL=postgresql://USER:PASSWORD@URL/DATABASE_NAME # Connection string.
PORT=4000 # Port the backend is going to run on.
```
Create a folder called 'uploads' in the ./deuterium directory. Uploaded files will be saved inside it.

# Setting up the database

Set up the local PostgreSQL database according to https://github.com/StingrayFG/deuterium/wiki/PostgreSQL-configuration#creating-a-local-database.

# Running the app

Now, cd into the deuterium directory and run the following:
``` 
npx prisma db-push
npm start
```

Next, cd into the deuterium-ui directory and run:
``` 
npm run dev
```

Now it is working!
The application will be available at the http://localhost:NEXT_PUBLIC_PORT (the port you specified in the .env file)
