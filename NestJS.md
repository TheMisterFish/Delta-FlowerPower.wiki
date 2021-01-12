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

### Sessions

## Public folder

## Tests


