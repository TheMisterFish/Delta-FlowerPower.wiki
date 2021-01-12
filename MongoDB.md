On this wiki page you can read about how MongoDB fits into the Flower Power project.

[[_TOC_]]

## Requirements
 - Docker ([download](https://docs.docker.com/desktop/))

## Getting started
To get started with MongoDB you follow these steps:
1. Clone or download the repository.
2. Run `docker-compose up --build` in the root directory

## Seed
In the `monog-init.sh` there is an initial seed for the database. This script is executed the first time mongodb is initialized. 
```sh
mongo -- "$MONGO_INITDB_DATABASE" <<EOF
    db.createUser({
        user: "$MONGO_INITDB_ROOT_USERNAME",
        pwd: "$MONGO_INITDB_ROOT_PASSWORD",
        roles: [{
            role: "readWrite",
            db: "$MONGO_INITDB_DATABASE"
        }]
    });

    db.users.insertOne({
        fullname: "researcher",
        email: "researcher@flowerpower.com",
        role: "researcher",
        password: "$INITIAL_PASSWORD"
    });

    db.users.insertOne({
        fullname: "admin",
        email: "admin@flowerpower.com",
        role: "admin",
        password: "$INITIAL_PASSWORD"
    });
EOF
```

## Initial users
With this seed two initial users are created. These users are:


| Email| Password |
|------|---------|
| researcher@flowerpower.com | Admin1234 |
| admin@flowerpower.com | Admin1234 |
