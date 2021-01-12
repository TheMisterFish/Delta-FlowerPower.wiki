On this wiki page you can read what the Nginx is and how it fits into the Flower Power project.

[[_TOC_]]

## Requirements
 - Docker ([download](https://docs.docker.com/desktop/))

## Getting started
To get started with Nginx you follow these steps:
1. Clone or download the repository.
2. Run `docker-compose up --build` in the root directory

## Dockerfile
The Dockerfile of Nginx looks like this:
```Dockerfile
FROM node:12-alpine as builder
WORKDIR /app
COPY . .
WORKDIR /app/research_platform
RUN npm install
RUN npm run build

FROM nginx
COPY --from=builder /app/research_platform/dist /var/www/html/research_platform
RUN rm /etc/nginx/nginx.conf
COPY nginx.conf /etc/nginx/nginx.conf
COPY mime.types /etc/nginx/mime.types
```
As you have already noticed, the research platform is inside the nginx folder. As you can see in this dockerfile the first six steps are building the research platform. After the build is complete it gets copied to nginx: `COPY --from=builder /app/research_platform/dist /var/www/html/research_platform`. The last three lines copy the configuration of nginx over to the docker container.

## Configuration
```conf
worker_processes 1;

events { worker_connections 1024; }

http {

    sendfile on;
    client_max_body_size 500M;

    upstream nest-api {
        server fp_nestjs:7080;
    }
    
    proxy_set_header   Host $host;
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Host $server_name;

    include mime.types;

    server {
		listen 7085;
		location / {
			root /var/www/html/research_platform;
		}
	}
    
    server {
        listen 7080;
        location ~* \.apk$ {
            proxy_pass         http://nest-api;
            proxy_redirect     off;
            types {
                application/vnd.android.package-archive apk;
            }

            add_header Content-Disposition "attachment";
        }
        location / {
            proxy_pass         http://nest-api;
            proxy_redirect     off;
        }
    }
}
```
In the configuration of nginx the rest api and the research platform are exposed. MongoDB is not being exposed since all the communication goes through nestjs.

The `client_max_body_size 500M;` defines how big the file upload can be. This affects the upload size of the weights and the upload size of the images of the results from the field application.