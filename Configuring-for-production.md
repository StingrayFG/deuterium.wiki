# Getting started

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

If you need to run the app in the development environment first, see https://github.com/StingrayFG/deuterium/wiki/Running-in-the-development-environment.

# Setting up images

## Pulling images

1. postgres
```
docker pull postgres
```
2. nginx
```
docker pull nginx
```

### Nginx configuration

If you are planning to use non self-signed certificates, install certbot (Instructions can be found here: https://certbot.eff.org/instructions?ws=nginx),

and see https://github.com/StingrayFG/deuterium/wiki/Nginx-Configuration#setting-up-with-certbot.

##

If you are going to use self-signed certificates, see https://github.com/StingrayFG/deuterium/wiki/Nginx-Configuration#setting-up-with-self-signed-certificates.

## Building images

Now, cd into the deuterium directory and build the image:
``` 
cd ./deuterium-ui
docker build -t deuterium-image .
```

Next, cd into the deuterium-ui directory and build the image:
``` 
cd ./deuterium
docker build -t deuterium-ui-image .
```

After that, cd into the nginx folder in the project root. 

Run the following to build the docker image:
```
cd ./nginx
docker build -t nginx-image .
```

# Starting on a VPS

**If you are setting up the app on a vps, see this first: https://github.com/StingrayFG/deuterium/wiki/Setting-up-with-docker-on-a-VPS.**

# Setting up with docker

Create the docker-compose.yml file in the project root or your home folder and paste the following inside:

```
services:
  nginx:
    image: nginx-image
    container_name: nginx
    restart: always
    volumes:
      - ./nginx-logs:/var/log/nginx
      # - /etc/letsencrypt:/etc/letsencrypt:ro - UNCOMMENT THIS ONLY IF YOU ARE USING CERTBOT
    depends_on:
      - deuterium
      - deuterium-ui
    ports: 
      - 8080:80
      - 443:443
    networks:
      - deuterium-network

  deuterium-ui:
    image: deuterium-ui-image
    container_name: deuterium-ui
    restart: always
    depends_on:
      - deuterium
    ports:
      - 3000:3000
    networks:
      - deuterium-network

  deuterium:
    image: deuterium-image
    container_name: deuterium
    restart: always
    volumes:
      - ./uploads-data:/app/uploads
    environment:
      - PORT=4000
      - DATABASE_URL=postgresql://postgres:313412098@postgresql/deuterium-db
    depends_on:
      - postgresql
    ports:
      - 4000:4000
    networks:
      - deuterium-network
  
  postgresql:
    image: postgres
    container_name: postgresql
    restart: always
    volumes:
      - ./postgres-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_USER=USER
      - POSTGRES_PASSWORD=PASSWORD
      - POSTGRES_DB=DATABASE_NAME
    ports:
      - 5433:5432 
    networks:
      - deuterium-network
      
networks:
  deuterium-network:
    driver: bridge
```

Now you are ready to start the app:
```
docker compose up
```







