On this wiki page you can read how you can add new detection models to the Flower Power project.

[[_TOC_]]

## Current setup
At this moment the project is build using one detection model which is YoloV5. The code to detect with the model is in the field application. The weights for the model can be uploaded through the research platform. To add new models to the project you can use Postman.

## Postman

![postman_call](uploads/42c0382c41cff7067bcc85bae39c1b49/postman_call.png)

In the screenshot above you can see the post call for creating an ai model. By using this call a new ai model gets created in the database. The research platform and the field application will recognize the new AI and you will be able to select it.

## Uploading weights

The next step is to upload weights for the ai model. Each ai model uses different weights. The weights can be uploaded through postman or the research platform.

## Field application

After the weights are uploaded there is one step remaining. This is implementing the ai model in the field application. To do this you need to add the python code for the desired ai model to the [python server](Python server). 

To add the model to the python server take a look at the code below:

```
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
As you can see the `message[0]` determines the action that the python server needs to execute. At this moment the only detection action is `DETECT_IMAGES`. This executes the `simple_detect_action` function. You could change the action into the following:

 - `DETECT_IMAGES_YOLOV5`
 - `DETECT_IMAGES_FASTER_R-CNN`

Then you can handle those two messages separately. When the YoloV5 action is requested the python server executes the YoloV5 script. Same goes for the Faster R-CNN script.