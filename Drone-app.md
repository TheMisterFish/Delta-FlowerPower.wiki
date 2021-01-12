# About the drone app

The drone app acts as a bridge between the field application and the drone. The app is made for android devices and is forked from the Rosetta drone repository which can be found [here](https://github.com/The1only/rosettadrone).

The drone app is made using Java in android studio. It uses the DJI Android mobile sd version 4.13 combined with the Mavlink version one.

# Requirements

To get the app up and running you'll need the following items:
* 

# Custom added

Though the app is forked from the Rosetta drone, a lot of custom functions and code had to be made to make sure the basic drone functions could be utilized. To make the code more readable it was devided in to different classes. The custom classes are:
* CommandsManager
* MissionManager
* FTPManager

The mediaManager from the DJI SDK toolkit has also been enabled in the app to be able to download images from the drone using the FTPManager. 

Down here you'll read more about the different classes that where added:

## CommandsManager

The commands manager listens to the CMD Mavlink commands.