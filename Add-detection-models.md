On this wiki page you can read how you can add new detection models to the Flower Power project.

[[_TOC_]]

## Current setup
At this moment the project is build using one detection model which is YoloV5. The code to detect with the model is in the field application. The weights for the model can be uploaded through the research platform. To add new models to the project you can use Postman.

![postman_call](uploads/42c0382c41cff7067bcc85bae39c1b49/postman_call.png)

In the screenshot above you can see the post call for creating an ai model. By using this call a new ai model gets created in the database. The research platform and the field application will recognize the new AI and you will be able to select it.

The next step is to upload weights for the ai model. Each ai model uses different weights.

After the weights are uploaded there is one step remaining. This is implementing the ai model in the field application. To do this you need to add the python code for the desired ai model to the [python server](Python server). 

Explain how the model also needs to be added to the field application

Conclusion?