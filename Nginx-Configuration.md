In this article, we are going to build the custom nginx image to simplify the deployment.

# Getting started
Create a new folder called nginx in the project root, then create two new files: Dockerfile and nginx.conf.

**Remember to specify the server_name value in the nginx.conf.**

# Setting up with self-signed certificates
Paste the following into respective files:
### Dockerfile:
```
FROM nginx

COPY nginx.conf /etc/nginx/nginx.conf
COPY nginx-selfsigned.crt /etc/nginx/nginx-selfsigned.crt
COPY nginx-selfsigned.key /etc/nginx/nginx-selfsigned.key

EXPOSE 443/tcp
```

### nginx.conf
```
events {
    worker_connections 1024;
}

http {  
  log_format main '$http_x_forwarded_for - $remote_user [$time_local] "$host" "$request" '
            '$status $body_bytes_sent "$http_referer" '
            '"$http_user_agent" $request_time';

  server {

    client_max_body_size 8M;

    listen 443 ssl;
    server_name DOMAIN_NAME;
    keepalive_timeout 60;

    ssl_certificate     nginx-selfsigned.crt;
    ssl_certificate_key nginx-selfsigned.key;
    ssl_protocols       TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    location /_next/ {
      proxy_pass http://172.17.0.1:3000/_next/;
    }

    location /favicon.ico {
      proxy_pass http://172.17.0.1:3000/favicon.ico;
    }

    location /__ENV.js {
      proxy_pass http://172.17.0.1:3000/__ENV.js;
    }


    location /backend/{
      proxy_pass http://172.17.0.1:4000/;
      proxy_set_header X-Forwarded-For $remote_addr;
    }


    location = / {
      proxy_pass http://172.17.0.1:3000;
    }

    location ~ "^/([a-zA-Z0-9+=]{6})/download$" {
      proxy_pass http://172.17.0.1:4000/file/$1/download;
    }

    location ~ "^/([a-zA-Z0-9+=]{6})$" {
      proxy_pass http://172.17.0.1:3000/$1;
    }
  }
}
```

# Setting up with certbot
Paste the following into respective files:
### Dockerfile:
```
FROM nginx

COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 443/tcp
```

### nginx.conf
```
events {
    worker_connections 1024;
}

http {  
  log_format main '$http_x_forwarded_for - $remote_user [$time_local] "$host" "$request" '
            '$status $body_bytes_sent "$http_referer" '
            '"$http_user_agent" $request_time';

  server {

    client_max_body_size 100M;

    listen [::]:443 ssl ipv6only=on;
    listen 443 ssl;
    server_name DOMAIN_NAME;

    ssl_certificate /etc/letsencrypt/live/h2cloud.space/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/h2cloud.space/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location /_next/ {
      proxy_pass http://172.17.0.1:3000/_next/;
    }

    location /favicon.ico {
      proxy_pass http://172.17.0.1:3000/favicon.ico;
    }

    location /__ENV.js {
      proxy_pass http://172.17.0.1:3000/__ENV.js;
    }


    location /backend/{
      proxy_set_header X-Forwarded-For $remote_addr;
      proxy_pass http://172.17.0.1:4000/;     
    }


    location = / {
      proxy_pass http://172.17.0.1:3000;
    }

    location ~ "^/([a-zA-Z0-9-_=]{6})/download$" {
      proxy_pass http://172.17.0.1:4000/file/$1/download;
    }

    location ~ "^/([a-zA-Z0-9-_=]{6})$" {
      proxy_pass http://172.17.0.1:3000/$1;
    }
  }
}

# Building the custom image

cd into the nginx folder in the project root. 

Run the following to build the docker image:
```
docker build -t nginx-image .
```