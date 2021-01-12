Since the communication between the drone-app FTP manager and the python drone-script is a bit complicated, this page is dedicated to explain how this works.

[[_TOC_]]

## The basics

The basic story goes as follows: 

The droneapp has a UDP receiver which receives packets and a UDP sender which can send packets. This is the same for the drone app. On both platforms the sending and receiving is asynchronous. This means that when packets are requested in the python part, we won't wait till a packet is received.

Doing this means that the python part is allowed to spam the receive packet command to Java.

The Java part will receive a packet-request and send the corresponding packet as quick as possible. 

When the Python part receives a packet, it will be saved in a list array containing a byte array for each packet it will receive. For each packet received in the Python part the corresponding bytearray in the list is filled with the bytes received and a counter is upped.

When the Python part is requesting the packages, it does this in a for loop. Each time before sending a request it checks the receive counter. If the received counter is 500 packets behind the sending packets function, it will wait until the received counter is only 100 packets behind. Then it will start spamming requests again.

After a while the for loop is done and all requests were sent. Now the Python part loops through the list array and checks if each value in the list array contains a byte array. If the list array contains a ``None`` Value, it will save the index of the position of the ``None`` value in a sepperate list. After checking the whole list array, we can loop through the new list and gather the last missing packets.  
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
 
The function contains a switch case which will check which command code is sent. Which command codes invoke which methods can be seen in the table below:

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

After some basic check to see if there is a file loaded and the offset of which packet of the file you want to get is not non-existent the packet you requested is sent. This is done as follows:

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

The FTP receiver is a function who listens to FTP based messages. The full function looks as follows:

```python
    def ftp_decoder(self, msg):
        payload = msg.payload
        # text = ""
        if payload[3] == 128:
            real_payload = bytearray(len(payload)-12)
            list_payload = []

            offset_list = [payload[8],payload[9], payload[10], payload[11]]
            offset_bytes = bytes(offset_list)
            myOffset = int.from_bytes(offset_bytes, "big")

            read_size = payload[4]

            counter = 0
            if(self.getting_download):
                for i in range(12, (read_size+12)):
                    real_payload[counter] = payload[i]
                    list_payload.append(payload[i])
                    counter = counter + 1
            else:
                for i in range(12, len(payload)):
                    real_payload[counter] = payload[i]
                    list_payload.append(payload[i])
                    counter = counter + 1

            if self.getting_fileList:
                payload_string = real_payload.decode("utf-8")
                items = payload_string.split("\\0F")
                for item in items:
                    splited_item = item.split("\\t")
                    if(len(splited_item) > 1) and (splited_item not in self.files):
                        self.files.append(splited_item)
                    pass
                self.getting_fileList = False
            if self.getting_file:
                payload_string = real_payload.decode("utf-8")
                self.size = payload_string
                self.size = re.search(r'\d+', self.size).group()
                self.getting_file = False
            if self.done_download == False and self.getting_download:
                self.downloaded = myOffset
                self.downloaded_array[myOffset] = list_payload
        else:
            self.client.sendSocketMessage("DRONERROR", "{'error':'Received a NAK message'}")
```

Each time a FTP function is called, a variable is changed so the FTP receiver knows which messages should be saved in what matter.


### Get files

The getting files function in the FTP receiver looks like this:
```python
payload_string = real_payload.decode("utf-8")
items = payload_string.split("\\0F")
for item in items:
    splited_item = item.split("\\t")
    if(len(splited_item) > 1) and (splited_item not in self.files):
        self.files.append(splited_item)
    pass
self.getting_fileList = False
```

It converts the received file-list string to an array with the file names.

### Opening file

To open a file, the ``MAV_open_file(file_id)`` function is called. After the function is called it will wait for the current file size to differ from 0. If it does not do this after a certain time, it will call the function again in the hope the Java part will send the file size back.

This is done as follows:
```python
self.size = 0

self.getting_file = True
payload = bytearray(251)
# Command = download file
payload[3] = 4
payload[12] = file_id
msg = self.vehicle.message_factory.file_transfer_protocol_encode(
        0,0,0,payload
    )
self.vehicle.send_mavlink(msg)
self.vehicle.flush()

time.sleep(1)

fail_counter = 0
while size == 0:
    time.sleep(0.5)
    fail_counter = fail_counter + 1
    if(fail_counter > 50):
        fail_counter = 0
        self.MAV_open_file(file_id)
```

### Downloading file

Before a file can be download, a file has to be opened using the ``Opening file`` function. If a file is open, refer to the ``open file`` function, and the download function is called. This function calculates the total amount of packages should be requested and then, using a while loop, each packet is requested. Before a request is sent, it will check the ``download_counter`` which is upped by the ``FTP Receiver`` function. If the ``download_counter`` is 500 packets behind the last requested packet, the download function will wait till the ``download_counter`` is only 100 or less packets behind before continuing.

This is done as follows:
```python
self.getting_download = True
packets = int(size) / (251-12)
packets = math.ceil(packets) - 1
time.sleep(1)
self.downloaded_array = [None] * packets
to_download = packets
downloaded_counter = 0
while True:
    if(downloaded + 500 < downloaded_counter):
        while downloaded + 150 < downloaded_counter:
            time.sleep(0.025)
    self.MAV_download_file(downloaded_counter)
    time.sleep(0.01)
    downloaded_counter = downloaded_counter + 1
    if downloaded_counter == to_download + 1:
        break
self.redownload()
```

As you can see, after the while loop finished, the redownload function is called. This function will check each packet for data, if a packet has ``None`` instead of a byte-array as data, it will append the index of the missing packet to a list. This list will be used to redownload each packet.

This is done as follows:
```python
ad_list = []
for i in range(len(self.downloaded_array)):
    if self.downloaded_array[i] == None:
        redownload_list.append(i)
if len(redownload_list) > 0:
    for i in range(len(redownload_list)):
        self.MAV_download_file(redownload_list[i])
        time.sleep(0.0025)
    time.sleep(2)
    redownload()
```

This function will repeat until each packet is filled with byte-array data.

### Saving file

Saving the file is done in a easy way: Each packet is added to one big byte-array and converted to an ``.JPG`` using the Python Pillow library. This is done as follows:

```python
full_array =[]
for i in downloaded_array:
        full_array += i
bytes = bytearray(full_array)
image = Image.open(io.BytesIO(bytes))
image.save(file_name)
```