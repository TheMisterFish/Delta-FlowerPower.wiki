Since the communication between the drone-app FTP manager and the python drone-script is a bit complicated, this page is dedicated to explain how this works.

[[_TOC_]]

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
* readFileToBytes

### Constructor

In the constructor certain variables and classes are set and used. The constructor uses the parent activity which can be found in the [MainActivity.java](https://git.fhict.nl/I382949/flowerpower/-/blob/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/MainActivity.java), the drone model which can be found in the [DroneModal.java](https://git.fhict.nl/I382949/flowerpower/-/blob/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/DroneModel.java) and the two variables currentFile and currentFileInPackets.

### manage_ftp

When receiving a FTP command in the [MAVlinkReceiver.java](https://git.fhict.nl/I382949/flowerpower/-/blob/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/MAVLinkReceiver.java) class, this command is send to the manage_ftp function inside the [FTPManager.java](https://git.fhict.nl/I382949/flowerpower/-/blob/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/FTPManager.java). 

First the manage_ftp function will get certain values for later use. These are the `session_id`, `OPcode` and the `offset`. The `offset` is calculated using the ``getOffset`` function.
 
The function contains a switch case which will check which command code is send. Which command codes invoke which methods can be seen in the table below:

| OPcode | Name | Method |
| ------ | ------ | ------ |
| 3 | ListDirectory | fetchFiles |
| 4 | OpenFileRO | openFile |
| 5 | ReadFile | readFile |

### getOffset

The ``getOffset`` function returns the offset integer from the header data of a message. When the [MAVlinkReceiver.java](https://git.fhict.nl/I382949/flowerpower/-/blob/master/droneapp/app/src/main/java/sq/rogue/rosettadrone/MAVLinkReceiver.java) receives the byte data, it automatically converts it to short values. The problem with short values is that a short is made up using 2 bytes. This means that for each short, only the first byte is interesting.

To get this offset the following function is ran:

```java
byte[] byteArray = new byte[4];

for(int i = 0; i <= 3; i++){
    int added = 8 + i;
    short x = new Short(payload[added]);
    byteArray[i] = (byte)(x & 0xff);
};

int offset = ByteBuffer.wrap(byteArray).getInt();
return offset;
```

This function gets the first byte of the short values 8 till 11. Then this small byte-array containing 4 bytes is converted to a big integer number and returned as the final offset value. 

### fetchFiles

The fetchFiles function returns all files found on the sd card of the drone. More about this function can be read [here](https://git.fhict.nl/I382949/flowerpower/-/wikis/Drone-app#fetch-files).

### openFile

The openFile function downloads a file from the drone sd card to the drone app. The ``file_id`` is found in the header data in the 12th byte value. In the ``manage_ftp`` function this value is converted from byte value to int value with the following line of code:
```java
int file_id = new Short(msg_ftp_item.payload[12]).intValue();
```

When downloading the file was successful, the file is read into a temporary variable as a big byte-array containing all byte data of the file. The byte-array is calculated using the ``readFileToBytes`` function.

After this the total packets variable is calculated by dividing the byte-array length by 239 (the amount of bytes we can send as data). In a forloop a byte-array is filled with smaller byte-array with a maximum length of 239. 

Here you can see the basic math flow used in this function:
```java
File = new File(some_image.jpg);
FileInBytes = readFileToBytes(File);

int payload_data_size = (251-12);
int total_file_size = (int) FileInBytes .length();
float total_packets_float = (float) total_file_size/payload_data_size; // we convert it first to a float to make math.ceil effective.
int total_packets = (int) Math.ceil(total_packets_float);
int bytes_to_add_size = 0;
int current_byte = 0;

currentFileInPacket = new byte[total_packets][];

for (int i = 0; i < total_packets; i++) {
    current_byte = payload_data_size * i; // 5.802.442 (+13 = 5.802.455)
    bytes_to_add_size = payload_data_size; //239
    if (current_byte + payload_data_size > FileInBytes .length) {
        bytes_to_add_size = FileInBytes .length - current_byte;
    }
    currentFileInPacket[i] = new byte[bytes_to_add_size];

    for (int j = 0; j < bytes_to_add_size; j++) {
        currentFileInPacket[i][j] = fetchedFile[current_byte + j];
    }
}
```

### readFile

The readFile function is a bit easier since we already converted the file we want to download into packets. First the header of the return data is set by doing the following:

```java
            int bytes_to_add_size = currentFileInPacket[offset].length;
            int bytes_with_header_size = bytes_to_add_size + 12;

            byte[] data = new byte[bytes_with_header_size];

//          Set offset from original payload
            for (int i = 8; i <= 12; i++) {
                short x = new Short(payload[i]);
                data[i] = (byte) (x & 0xff);
            }
//          Set session
            data[2] = (byte) session_id;
            data[4] = (byte) bytes_to_add_size;
```

After some basic check to see if there is a file loaded and the offset of which packet of the file you want to get is not non-existent the packet you requested is send. This is done as follow:

```java
for (int i = 0; i < bytes_to_add_size; i++) {
    int added = i + 12;
    data[added] = currentFileInPacket[offset][i];
}
mModel.send_command_ftp_bytes_ack(MAVLINK_MSG_ID_FILE_TRANSFER_PROTOCOL, data);
```

### readFileToBytes

The readFileToBytes function is used in the ``openFile`` function. It's only purpose is to convert a file to a byte array and is done in the following way:

```java
    private byte[] readFileToBytes(File file) throws IOException {
        byte[] bytes = new byte[(int) file.length()];
        FileInputStream fis = null;
        try {
            fis = new FileInputStream(file);
            //read file into bytes[]
            fis.read(bytes);
        } finally {
            if (fis != null) {
                fis.close();
            }
        }
        return bytes;
    }
```

## Python part

### FTP Receiver

### Get files

### Opening file

### Downloading file

### Saving file