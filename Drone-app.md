# About the drone app

The drone app acts as a bridge between the field application and the drone. The app is made for android devices and is forked from the Rosetta drone repository which can be found [here](https://github.com/The1only/rosettadrone).

The drone app is made using Java in android studio. It uses the DJI Android mobile sd version 4.13 combined with the Mavlink version one.

* [Requirements](#requirements)
* [Building from source](#building-from-source)
* [How the app works](#how-the-app-works)
* [Mavlink](#mavlink)
* [Custom added](#custom-added)
  * [CommandsManager](#commandsmanager)
  * [MissionManager](#missionmanager)
  * [FTPManager](#ftpmanager)
    * [Fetch files](#fetch-files)
    * [Open file](#open-file)
    * [Read file](#read-file)
* [Folder structure](#folder-structure)

# Requirements

To get the app up and running you'll need the following android studio requirements:

* Gralde 3.5.3
* CMake 3.10.2
* SDK 28 (minimal is 22)
* NDK 22.0.5 (or higher) 

# Building from source

1. Clone or download the repository.

2. In Android Studio, select **File->New->Import Project** and navigate to the downloaded folder.
 
3. Sign up for the DJI Developer Program at https://developer.dji.com/mobile-sdk/ and create an Application key. The package name should be sq.rogue.rosettadrone.
 
4. Create a new file called keys.xml in the /values folder, and insert the following:
    ```
    <?xml version="1.0" encoding="utf-8"?>
    <resources>
        <string name="dji_key">INSERT KEY HERE</string>
    </resources>
    ```
    
5. Run **Build->Make Project**

# How the app works

As stated above, the app acts as a bridge between the field application and the drone. This is done by using the Mavlink protocol. The application has a UDP receiver and sender which listens to mavlink messages. The messages are ported to the MAVLinkReceiver class which will send the message to the correct function by using a switch case.

# Mavlink

Mavlink is a rather usefull protocol which can be used to control RC vehicles such as RC boats, RC cars but also drones.  
The protocol is a UDP based message protocol which can consist of a maximum of 251 bytes per message. The first 12 bytes are used as header data, the remaining 239 bytes can be used for byte data.

The format of the protocol can be seen here below:

```<INDEX> <CURRENT WP> <COORD FRAME> <COMMAND> <PARAM1> <PARAM2> <PARAM3> <PARAM4> <PARAM5/X/LATITUDE> <PARAM6/Y/LONGITUDE> <PARAM7/Z/ALTITUDE> <AUTOCONTINUE>```

For more information about the Mavlink protocol you can check out the following pages:

| Page | Expalins |
| ------ | ------ |
| [Mavlink home](https://mavlink.io/en/) | Introduction to mavlink |
| [Common messages](https://mavlink.io/en/messages/common.html) | The common used mavlink messages |
| [Micro services](https://mavlink.io/en/services/) | For usage of camera, ftp, and much more |

# Custom added

Though the app is forked from the Rosetta drone, a lot of custom functions and code had to be made to make sure the basic drone functions could be utilized. To make the code more readable it was devided in to different classes. The custom classes are:
* CommandsManager
* MissionManager
* FTPManager

The mediaManager from the DJI SDK toolkit has also been enabled in the app to be able to download images from the drone using the FTPManager. 

Down here you'll read more about the different classes that where added:

### CommandsManager

The commands manager receives all the ``MAVLINK_MSG_ID_COMMAND_LONG`` commands which are used to send simple command to the drone which it has to execute.

The class can be found here: [CommandsManager.java](https://git.fhict.nl/I382949/flowerpower/-/tree/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/CommandsManager.java).

### MissionManager

The mission manager receives the ``MAVLINK_MSG_ID_MISSION_ITEM`` commands which enable the use of DJI missions and waypoints. When a ``MAVLINK_MSG_ID_MISSION_ITEM`` is send it will be posted to the ``manage_mission`` function in the mission manager class. This function contains a switch case which checks the type of message. The following type of missions can be received and processed:

| Message | Description |
| ------ | ------ |
| MAV_CMD_NAV_WAYPOINT| Adds a waypoint item to a new mission |
| MAV_CMD_MISSION_START| Does nothing yet | 
| MAV_CMD_NAV_LAND | Does nothing yet |
| MAV_CMD_NAV_TAKEOFF | Does nothing yet |
| MAV_CMD_NAV_RETURN_TO_LAUNCH | Does nothing yet |

The class can be found here: [MissionManager.java](https://git.fhict.nl/I382949/flowerpower/-/tree/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/MissionsManager.java).

### FTPManager

The FTP Manager enables the use of the basic FTP commands using Mavlink. Currently the following FTP actions are added to the drone app:
* Fetch files (Returns a list of files on the drone's sd card)
* Open file for reading (download a file from the drone's sd card to the app)
* Read file (Read file per packet of 239 bytes)

The class can be found here: [FTPManager.java](https://git.fhict.nl/I382949/flowerpower/-/tree/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/FTPManager.java).

##### Fetch files

The fetch files returns a list of files on the sd card. Since we are only allowed to send a maximum of 239 bytes of the Mavlink protocol it is adviced to follow the following steps when getting the file list:

1. Get all files, returns a string of maximal 239 bytes.
2. Count files found in the string.
3. Get all files with a offset of the counted files of the previous string.

The string has the following format:
```FTestFile3.xml\t223\0FTestFile4.xml\t755568\0FTestFile5.xml\t11111\0```

| Start file name | File name | Stop filename | File size | End |
| ------ | ------ | ------ | ------ | ------ | 
| F | TestFile3.xml | \t | 223 | \0 |

The fetch file command for Mavlink looks as following:
| Header byte 0 | Header byte 1 | Header byte 2 | Header byte 3 | Header byte 4 | Header byte 5 | Header byte 6 | Header byte 7 | Header byte 8 - 11 | Header byte 12 |
| ------ | ------ | ------ | ------ | ------ |  ------ |  ------ |  ------ |  ------ | ------ |
| 0 | 0 | 0 | 3 (get files command) | 0 | 0 | 0 | 0 | offset (big integer) | 0 |

##### Open file

The open file function downloads a file from the sd card to the app. After the download was complete the file will be read as a byte array. This byte array will be chopped in to smaller arrays of a maximum of 239 bytes. 

The reason we "pre-chop" the byte array is related to performance. By "pre-chopping" the app will have less difficulty processing the ``Read file`` function and performs faster and better.

The download command for Mavlink looks as following:
| Header byte 0 | Header byte 1 | Header byte 2 | Header byte 3 | Header byte 4 | Header byte 5 | Header byte 6 | Header byte 7 | Header byte 8 - 11 | Header byte 12 |
| ------ | ------ | ------ | ------ | ------ |  ------ |  ------ |  ------ |  ------ | ------ |
| 0 | 0 | 0 | 4 (download command) | 0 | 0 | 0 | 0 | offset (big integer) | 0 |

##### Read file

The read file function returns the packet of a file by offset. This means if you need to get the first packet, the offset will be 0. The last packet can be calculated with the following equation: ```int total_packets = Math.ceil(filesize / 239)```

Inside Java the total packets have to be calculated to a float value first before math ceiling it and turning it in to an integer. This looks as following:

```java
float total_packets_float = (float) total_file_size/payload_data_size;
int total_packets = (int) Math.ceil(total_packets_float);
```

The read file command for Mavlink looks as following:
| Header byte 0 | Header byte 1 | Header byte 2 | Header byte 3 | Header byte 4 | Header byte 5 | Header byte 6 | Header byte 7 | Header byte 8 - 11 | Header byte 12 |
| ------ | ------ | ------ | ------ | ------ |  ------ |  ------ |  ------ |  ------ | ------ |
| 0 | 0 | 0 | 5 (get files command) | 0 | 0 | 0 | 0 | offset (big integer) | 0 |

# Folder structure

The folder structure of the Java inside android studio part looks as following:
![image](uploads/34399d857ed1d19c1236f87ecc32f027/image.png)

The folder structure of the front-end part inside android studio of the drone app looks as following:
![image](uploads/dc325ea8c37b06e1c2ad6acdb7c6e18e/image.png)