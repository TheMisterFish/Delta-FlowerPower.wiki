On this wiki page you can read about how postman fits into the Flower Power project.

[[_TOC_]]

## Requirements
 - Postman ([download](https://www.postman.com/downloads/))

## Getting started
To get started with postman you follow these steps:
1. Clone or download the repository.
2. Open the file `documentation/postman/ flowerPower.postman_collection.json` with postman

## Folder structure
The folder structure of postman looks like this:

![postman](uploads/57768028c2dc55beefd5d70358734669/postman.png)

For every endpoint there is a folder. At the bottom there are two actions, `login` and `get me`. Login is used to login the system. After logging in every subsequent request uses the JWT from the login.

![postman_call](uploads/c0086a097a6f3a13641eb8573ca13778/postman_call.png)

In the above screenshot you see two variables. The first one is the `{{host}}` this is the base url. The second variable is `{{token}}`. The token is the JWT retrieved by logging in. All the post and update calls have prefilled information which you can use.