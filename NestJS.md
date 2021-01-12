The RESTful API for the project is made using NestJS, a typescript based MVC framework. On this page you'll read how the framework is used in the Flower Power project.

[[_TOC_]]


## Requirements
 - Npm 6.13.4 (or higher)

## Getting started

### Development
To start the nestjs server, follow these steps:
1. Clone or download the repository.
2. Open the command line in the `nestjs` folder.
3. Run `npm i`
4. Run `npm run start:debug`.

### Production
To build it you change step 4 with this command: `npm run start:prod`

## Different modules

### Auth

The Auth module is used to validate and login users. When a user logs in a JWT token is generated which allows the user to use different routes for a certain time. The user role is also stored in this JWT token. This can be used throughout the REST api to check if the user has the correct role to perform a action.

### Users

The User module contains all user routes. Admins can create, update and remove a user here as well as the default REST api actions.

### Aimodels

The AI models module allows users to create a new AI type such as YoloV5, Faster RCNN, YoloV4 etc. This module also allows user to upload weights for the created AI models. This way weights can be updated using the data gathered from the field application.

### Locations

The Locations module is used to create locations used in researches. These locations contain 4 GPS coordinates which will be used in the field application to [calculate the different waypoints](Calculate waypoints).

### Researches

The researches module is used to create new researches which can be selected in the field application. A research contains a location and the user information of the person who made the research. 

If a research is conducted in the field application, the data of that research will be saved as a session which is linked to the research.

### Sessions

The session module allows users to upload data gained from a research. In the research platform this data can be viewed. Sessions allow multiple users to conduct the same research without the data interfering with each other.

## Public folder

The public folder contains the following folders:

* public/files/weights
* public/files/builds

### Weights

The weights stored in the public folder are stored using the ID of the AI model. This looks like this:
```./public/files/weights/5ffc8030e383f143f8ab4cff/best.pt```

In the example above, the id ``5ffc8030e383f143f8ab4cff`` refers to the YoloV5 model which is defined in the database NestJS uses.

### Builds

The builds folder contains the field application and drone app apk. The field application can be download in two ways:
1. Getting the win-bundeled.zip
2. Getting the setup.exe

The drone apk is zipped to enable downloading it.

All files are generated as a step inside the Jenkinsfile. More information about this can be found [here](Jenkins setup).

## Tests

The NestJS application also includes unit test files. In each module you will find a ``{name}.service.spec.ts`` file. 

When running the test command, each of these files will be ran. If there are 0 errors, the test will complete. This is used inside of Jenkins to make sure everything can and will build correctly.

To run the unit tests, run the following command:

> ```npm run test```




