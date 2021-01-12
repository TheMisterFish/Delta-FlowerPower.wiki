Since the communication between the drone-app FTP manager and the python drone-script is a bit complicated, this page is dedicated to explain how this works.

## The basics

The basic story goes as follow: 

The droneapp has a UDP receiver which receives packets and a UDP sender which can send packets. This is the same for the drone app. On both platforms the sending and receiving is asynchronous. This means that when packets are requested in the python part, we won't wait till a packet is received.

Doing this means that the python part is allowed to spam the receive packet command to Java.

The Java part will receive a packet-request and send the corresponding packet as quick as possible. 

When the Python part receives a packet, it will be saved in a list array containing a byte array for each packet it will receive. For each packet received in the Python part the corresponding bytearray in the list is filled with the bytes received and a counter is upped.

When the Python part is requesting the packages, it does this in a for loop. Each time before sending a request it checks the receive counter. If the received counter is 500 packets behind the sending packets function, it will wait until the received counter is only 100 packets behind. Then it will start spamming requests again.

After a while the for loop is done and all requests where send. Now the Python part loops through the list array and checks if each value in the list array contains a byte array. If the list array contains a ``None`` Value, it will save the index of the position of the ``None`` value in a sepperate list. After checking the whole list array, we can loop through the new list and gather the last missing packets.  
This process is repeated until the list array containing the different byte arrays is fully filled.

The list array containing the byte arrays is transformed into one huge byte-array and then transformed to a ``.JPG`` file format. Now the download is complete and a new image should be saved.

## Java part

The FTP functions inside of the Java part can be found in the [FTPManager.java](https://git.fhict.nl/I382949/flowerpower/-/blob/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/FTPManager.java) file. In here we the following functions:

* Constructor 
* manage_ftp
* getOffset
* fetchFiles
* openFile
* readFile

### Constructor

In the constructor certain variables and classes are set and used. The constructor uses the parent activity which can be found in the [MainActivity.java](https://git.fhict.nl/I382949/flowerpower/-/blob/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/MainActivity.java), the drone model which can be found in the [DroneModal.java](https://git.fhict.nl/I382949/flowerpower/-/blob/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/DroneModel.java) and the two variables currentFile and currentFileInPackets.

### manage_ftp

When receiving a FTP command in the [MAVlinkReceiver.java](https://git.fhict.nl/I382949/flowerpower/-/blob/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/MAVLinkReceiver.java) class, this command is send to the manage_ftp function inside the [FTPManager.java](https://git.fhict.nl/I382949/flowerpower/-/blob/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/FTPManager.java). The function contains a switch case which will check which command code is send. Which command codes invoke which methods can be seen in the table below:

| Code | Code value | Method |
| ------ | ------ | ------ |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |
| cell | cell | cell |

## Python part