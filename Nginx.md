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

## Configuration