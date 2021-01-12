The project makes use of docker-compose to easily startup and deploy the project. On this page you'll read about the configuration of docker-compose in the Flower Power project.

In the Flower project we use **Docker compose version 3.7** and the docker-compose file can be found [here](https://git.fhict.nl/I382949/flowerpower/-/blob/master/docker-compose.yml).

[[_TOC_]]

## Services

The docker compose file contains in total 3 services. These are:
* fp_nestjs,   the flower power nestjs server
* db,          the mongodb database
* nginx,       the nginx webserver

### fp_nestjs

```docker-compose
  fp_nestjs:
    build:
      context: ./nestjs
    container_name: "fp_nestjs"
    env_file:
      - .env
    environment:
      PORT: ${NESTJS_PORT}
      DEBUG_MODE: ${NESTJS_DEBUG_MODE}
      MONGO_CONNECTION_STRING_DEBUG: ${NESTJS_MONGO_CONNECTION_STRING_DEBUG}
      MONGO_CONNECTION_STRING_PROD: ${NESTJS_MONGO_CONNECTION_STRING_PROD}
    volumes:
      - nestjsvol:/app/public
    depends_on:
      - db
    networks:
      - flowerpower_bridge
    expose:
      - "7080"
```


### db

```docker-compose
  db:
    build:
      context: ./mongodb
    container_name: "fp_mongodb"
    env_file:
      - .env
    networks:
      - flowerpower_bridge
    command: mongod --auth --port 27018
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_USERNAME}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_PASSWORD}
      MONGO_INITDB_DATABASE: flowerpower
      INITIAL_PASSWORD: ${INITIAL_PASSWORD}
    ports:
      - 27018:27018
    volumes:
      - mongovol:/home/mongodb
      - mongovol:/data/db
```


### nginx

```docker-compose
  nginx:
    container_name: "fp_nginx"
    build:
      context: ./nginx
    logging:
      options:
        tag: "{{.DaemonName}}(image={{.ImageName}};name={{.Name}};id={{.ID}})"
    networks:
      - flowerpower_bridge
    ports:
      - 7080:7080
      - 7085:7085
      # - "82:82"
    restart: on-failure
    depends_on:
      - fp_nestjs
```


## Volumes

The volumes make sure that when the docker containers are restarted, the data each container ,with a volume has, is not deleted.

Currently the ``fp_nestjs`` and ``db`` services are the only two services that use a corresponding volume.

## Network

To enable the containers to communicate with each other, a bridge network is setup. The network is setup as follow:

```docker-compose
  flowerpower_bridge:
    name: flowerpower_bridge
    driver: bridge
```


