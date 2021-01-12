To deploy the project all you need is a server which runs docker.

The project is set up with docker-compose, you can read more about this on [The docker compose wiki page](Docker compose)

These are the steps to deploy the project on a server:
1. Clone or download the repository on the server.
2. Run `docker-compose up --build` in the root folder.

Alternatively step 1 could be skipped. As described in the [Todo's](Docker compose) the docker images could be stored in a cloud repository. The server could then pull those images and deploy using only a docker compose.

