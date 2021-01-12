On this wiki page you can read what the python server is and how it fits into the Flower Power project.

[[_TOC_]]

## Requirements and installation

The requirements of the python server can be found in [``field_application/public/backend/requirements.txt``](https://git.fhict.nl/I382949/flowerpower/-/blob/master/field_application/public/backend/requirements.txt)

To install the requirements run the following command using python 3.8.7:

> ```python -m pip install -R /field_application/public/backend/requirements.txt```

### Build to .exe

To build the python api.py to a executable which electron can access, run the following command in the root of the field application folder:

> ```npm run electron:winbuild```


## Field application
The python server is part of the field application. In the background.js from the field application the python server is created:

```javascript
function createPythonProcess() {
    const script = getPythonScriptPath();

    if (packaged()) {
        pythonProcess = require('child_process').execFile(script);
    } else {
        pythonProcess = require('child_process').spawn('python', [script]);
    }

    pythonProcess.stdout.on('data', function(data) {
        console.log('PYTHON: stdout:', data.toString());
    })

    pythonProcess.stderr.on('data', function(data) {
        //Here is where the error output goes
        console.log('PYTON: stderr:', data.toString());
    });
}
```

If the app is in development mode it is not packaged and can be spawned. If the app is in production mode it the python server can only be started by using execFile. In the pythonProcess.stdout.on the field application listens for logs from the python server. Those logs are then printed to the console of the field application.

```javascript
pythonProcess.stdout.on('data', function(data) {
        console.log('PYTHON: stdout:', data.toString());
    })
```

## Python server
The python server can be found under public/backend/api.py. The initialization of the server looks like this:

```python
if __name__ == '__main__':
    factory = WebSocketServerFactory("ws://127.0.0.1:9000")
    factory.protocol = MyServerProtocol

    reactor.listenTCP(9000, factory)
    reactor.run()
``` 

First the websocket server starts at ws://127.0.0.1:9000. Then the server protocol is registered. In this server protocol the`onConnect`, `onOpen`, `sendSocketMessage`,`onMessage` and `onClose` methods are defined. The `onMessage` function can be seen below:

```python
def onMessage(self, payload, isBinary):
        self.sendSocketMessage("RECEIVED PAYLOAD!")
        message = json.loads(payload)
        if message[0] == "DETECT_IMAGES":
            thread = threading.Thread(
                target=simple_detect_action, args=(self, message[1], message[2], float(message[3]), int(float(message[4])))).start()
        if message[0] == "DRONE_INIT":
            connection_string = message[1]
            ftp = message[2]
            fly_height = message[3]
            thread = threading.Thread(
                target=start_drone_script, args=[self, connection_string, ftp, fly_height]).start()
        if message[0] == "DRONE_EMERGENCY_STOP":
            thread = threading.Thread(
                target=safe_stop_drone_script, args=[self]).start()
        if message[0] == "DRONE_STOP":
            thread = threading.Thread(
                target=safe_stop_drone_script, args=[self]).start()
        if message[0] == "DRONE_MESSAGE":
            msg = message[1]
            data = message[2]
            thread = threading.Thread(
                target=send_drone_message, args=[self, msg, data]).start()
```
As you can see the onMessage function is a big if statement which relies on `message[0]`. `message[0]` contains the action that the python server needs to execute. In the first if statement you can see that it checks if the action is `DETECT_IMAGES`.

The `DETECT_IMAGES` action executes the simple_detect_action function which can be seen below:
```python
def simple_detect_action(client, weights_directory, input_directory, confidence, image_size):
    client.sendSocketMessage("Splitting images")

    if not os.path.exists(TEMP_PATH):
        os.makedirs(TEMP_PATH)
    else:
        shutil.rmtree(TEMP_PATH)
        os.makedirs(TEMP_PATH)

    split_images(input_directory, TEMP_PATH, image_size)

    client.sendSocketMessage("Executing simple detect script")
    thread = threading.Thread(target=detect, args=(
        client, weights_directory, image_size, confidence, TEMP_PATH))
    thread.start()
    thread.join()
    client.sendSocketMessage("Finished simple detect script")

    shutil.rmtree(TEMP_PATH)
```
Before the images are going through the detection ai they are first splitted into smaller images. This is done using the `split_images` function. This function splits the images and puts them in a temporary folder. After the images are splitted the detection script is executed. The detection script gets executed on a different thread: `thread = threading.Thread(target=detect, args=(
        client, weights_directory, image_size, confidence, TEMP_PATH))`. By doing this the websocket server can still do other actions like sending messages back to the client.

### Splitter
The splitter prepares the images for the detection ai. The splitter has a naming convention for the splitted images: 
```python
new_image_name = f'{image[:-4]}#{width_counter}_{height_counter}#.JPG'
```
The `width_counter` and the `height_counter` keep track of the position of the splitted image in the original image. By keeping track of this it is possible to reconstruct the original image. This position is also used in the detection script. The detection script uses this as an offset for the detection boxes.

### YOLO V5 detection
The YOLO V5 detection is done with this script:
```python
def detect(client, weights, img_size, confidence, source):
    model = torch.hub.load('ultralytics/yolov5', 'custom', path_or_model=weights)

    for file in os.listdir(source):
        image = cv2.imread(os.path.join(source, file))[:, :, ::-1]

        results = model(image, size=img_size)

        bounding_boxes = []

        file_name = os.path.basename(file).split("#")[0]
        file_position_x = int(file.split("#")[1].split("_")[0])
        file_position_y = int(file.split("#")[1].split("_")[1])
        offset_x = file_position_x * img_size
        offset_y = file_position_y * img_size

        for result in results.xyxy[0]:
            bounding_box = calcBox(result[0].numpy(), result[1].numpy(), result[2].numpy(), result[3].numpy(), img_size, img_size, offset_x, offset_y)
            bounding_boxes.append(bounding_box)
        
        if len(bounding_boxes) > 0:
            client.sendSocketMessage("BOUNDING_BOXES", {"image": file_name, "boundingBoxes": bounding_boxes})
    client.sendSocketMessage("DETECTION_FINISHED")
```
As you can see in the first line `def detect(client, weights, img_size, confidence, source):` one of the parameters is client. This client is the websocket client which requested the action. The python server can send messages back to the client using the `sendSocketMessage` function. The first parameter is the action of the message. An example of a websocket message can be seen below:\
`client.sendSocketMessage("BOUNDING_BOXES", {"image": file_name, "boundingBoxes": bounding_boxes})`\
Here the bounding boxes are send back to the client.

### Drone script

The drone script is used in the field application to connect to the drone and send messages to control the drone. Since the drone will be in the air, the drone script needs to have a solid connection with the controller. For this reason, the drone script is wrapped in a Threaded class which runs a while loop to keep alive.

Inside the [api.py](https://git.fhict.nl/I382949/flowerpower/-/blob/master/field_application/public/backend/api.py) there are 4 main drone-script functions:

* ``start_drone_script``: Start drone_script
* ``safe_stop_drone_script``: Emergency(/safe) drone_script
* ``stop_drone_script``: Stop drone_script
* ``send_drone_message``: Send data/call commmands to drone_script

When the drone_script thread is called, it is called by the web-socket server class which will send it self as the client parameter for the drone-script class. This way the drone-script is allowed to send web-socket messages directly which can include info, error or other important data.

#### Start drone script

> Called by "DRONE_INIT" Message

The start drone_script function will start the thread which controls the drone. The function contains 4 important parameters:  
* client              - The web-socket client which enables the send message function
* connection_string   - The connection string to connect to the drone-app
* ftp                 - Boolean if FTP is used yes or no
* fly_height          - Fly height integer

#### safe stop drone script

> Called by "DRONE_EMERGENCY_STOP" Message

The safe stop function will try to safely stop the drone. Inside the drone-script this will call the following methods:

```python
if(self.vehicle == None):
    self.stop()
    return
self.MAV_pauze()
self.MAV_clear_mission()
self.MAV_return_to_launch()
time.sleep(4)
self.MAV_land()
self.stop()
```

This will try to first return the drone to the safe home position before landing and stopping the drone-script thread.

#### stop drone script

> Called by "DRONE_STOP" Message

The stop function will instantly stop the drone-script thread in a unsafe matter, this function should not be used without care but more as a last resort.

#### send drone message

> Called by "DRONE_MESSAGE" Message

The send message function allows to communicate with the drone using basic important functions. The functions are listed in the table below:

| Function | Description | Params |
| ------ | ------ |  ------ |
| vehicle_connect | Connects the vehicle | None |
| downloadFile | Downloads a file | file_id, file_name (data [0] and [1]) |
| downloadUnknownFiles | Download all new files | None |
| getFileList | Gets file list from sd card | None |
| initFileList | Get initial files form sd card to ignore | None |
| goHome | Send drone home | None |
| doLand | Lands drone on current position | None |
| aimGimbal | Points the camera down | None |
| homeGimbal | Points the camera to 0 degrees | None |
| doPauze | Pauze the drone (mid-mission) | None |
| doStartMission | Start a mission | None |
| addWaypoints | Create a mission using waypoints | heading, waypoints (data [0] and [1]) |