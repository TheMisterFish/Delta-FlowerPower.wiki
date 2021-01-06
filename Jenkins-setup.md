# Flower Power Jenkins

On this wiki page you will read about Jenkins and how to configure it and set it up for the Flower Power project.

In the Flower Power project, Jenkins is used to automate the building for the drone application (apk) and the python backend and field application front-end (python and electron). Furthermore Jenkins is used to test the nestjs application and deploy everything (on the master branch) using docker compose.

# Files

The files used to set up Jenkins in a docker container can be found [here](wikipage). Here you see a table with each file and description for what it is used:

| File | Description |
| ------ | ------ |
| cell | cell |
| cell | cell |

# Jenkinsfile

The Jenkinsfile, which can be found in the root of the project, contains the instructions that Jenkins will follow each time a commit is pushed to a branch. The Jenkinsfile contains instructions for the following parts of the project:

* Touch .env file so we can use the envirement variables
* Build droneapp APK
* Build field application (python part)
* Build field application (electron part)
* Zip and copy files to nestjs public folder
* NestJS API Tests
* Deploy (only on master)

# Jenkins setup
