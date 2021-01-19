Welcome to the Git wiki from the Flower Power project. In this git repository is the source code from the project. Using the table of contents below you can navigate to the different sections of the wiki.

# In this wiki

## About Flower Power

* [About Flower Power](About Flower Power)
* [Project structure](Project structure)

## Different parts of the project

* [Field application](Field application)
* [Research platform](Research platform)
* [Drone app](Drone app)
* [NestJS](NestJS)
* [MongoDB](MongoDB)
* [Nginx](Nginx)

## Extra information

* [Postman](Postman)
* [Calculate waypoints](Calculate waypoints)
* [Droneapp-Python FTP](Droneapp-Python FTP)
* [Building files](Building files)
* [Python server](Python server)
* [Training an AI](https://git.fhict.nl/I382949/flowerpower/-/tree/master/documentation/detection)

## Deployment and CI/CD

* [Jenkins setup](Jenkins setup)
* [Docker-compose](Docker-compose)
* [Deployment](Deployment)

# Todo and future wishes

In this section you'll read about what has to be done before the project can be used in production and the future feature wishes for the project.

## Todo

| Todo | Description |
|------|---------|
| Docker images | Upload the docker images to a remote repository ([Dockerhub](https://hub.docker.com)) |
| AI models | Add more AI models to the field application |
| Tests | Write tests for the functionality of the system (end-to-end tests, unit tests) |
| Domain name | Connect a domain to the project |
| Data visualization | Visualize the results from the researches |
| Publish Droneapp | Make the Droneapp available as a downloadable file on Nestjs |
| Fix app icons | Make use of a custom icon for the reserach platform, field application and drone application. |
| Link dronekit | Methods for flying the drone are made in the field app but need to be linked to the front-end |
| Test/fix drone app waypoints | Currently there is no way of telling if the waypoints work using the fielapp |
| Test & fix drone app logger | The logger in the active drone research page does not work yet |
## Future wishes

**Field app**
- [ ] Add YoloV4 AI model in field application
- [ ] Add YoloV3 AI model in field application
- [ ] Add Faster RCNN AI model in field application
- [ ] Add detectron2 AI model in field application
**Drone app**
- [ ] Change SDK version from 4.13 to 4.14
- [ ] Replace mini map in drone app with google mini map
- [ ] Add more FTP features: ``TerminateSession``,``ResetSessions``,``CreateFile``, ``WriteFile``,``RemoveFile``, [etc.](https://mavlink.io/en/services/ftp.html#opcodes)

> Note that Rosetta drone could also be used for this project if it has updated some features!

# Developers

* SueñoDe Kort
* Vincent Venhuizen