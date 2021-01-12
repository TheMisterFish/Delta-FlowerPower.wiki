On this wiki page you can read what the Field application is and how it fits into the Flower Power project.

[[_TOC_]]

## Requirements
 - Python 3.8.7
 - Npm 6.13.4 (or higher)

## Getting started

### Development
The python server is part of the field application! To start it you follow these steps:
1. Clone or download the repository.
2. Open the command line in `field_application`.
3. Run `npm i`
4. Run `python3 -m pip install -R ./public/backend/requirements.txt`
5. Run `npm run electron:serve`.

### Production
To build it you change step 5 with this command: `npm run flowerpower:build`

## Electron
For the Flower Power project the field application was created using Electron. Electron has several advantages compared to other desktop application frameworks:

- Electron actually renders a web page, which is just HTML, CSS and Javascript
- Since it renders a webpage it is possible to use web frameworks like Vue
- Electron is cross-platform compatible

As you can see in the diagram below Electron consists of windows and a main / browser process. This main process has access to the nodejs runtime environment. The window, which is the UI, doesn't have access to the environment. Instead it communicates with the main process using IPC. In the main process it is possible to use APIs native to the operating system. Using the IPC it is possible to use native APIs in the window.

![electron](uploads/608870323cfb0146a03961caeb3f2a17/electron.png)

## Vue
The research platform uses Vue. To make the field application integrate more with the project it was also developed in Vue. Vue is a javascript framework to create frontend applications. The workflow with Vue and Electron looks like this:

```javascript
if (process.env.WEBPACK_DEV_SERVER_URL) {
        // Load the url of the dev server if in development mode
        await win.loadURL(process.env.WEBPACK_DEV_SERVER_URL)
        if (!process.env.IS_TEST) win.webContents.openDevTools()
    } else {
        createProtocol('app')
        // Load the index.html when not in development
        win.loadURL('app://./index.html')
    }
```

As you can see Electron will switch the window url based on the environment. During development Vue will be served and electron can load in the url (for example http://localhost:8080). During production Vue has created a static dist folder which is optimized. As you can see in the else statement Electron will use the index.html from the dist folder to serve the content.

## The application
The field application is used to work on the researches and perform object detection. The opening screen looks like this:

![Field_app](uploads/4195300a982a6804a7c7146402451318/Field_app.png)

In the application you can see that there are two options. The first option is to work on the research with the drone. Choosing this you will be guided through setting up the drone to take photos of the area you want to research. The second option is to work on the research using images which are already present on your computer (or SD card).

### Drone research
As stated before the drone research flow guides you through setting up the drone.

![drone_research](uploads/2c7e19070e1b7f9cb1faac6e810a46f4/drone_research.png)

As you can see in the screenshot above there are three types of settings:

- Flight settings
- Camera settings
- Other settings

The flight settings determine the height that the drone will fly at. The camera settings determine the images that the drone will take. The other settings include the possibility to make use of FTP. Choosing this option the drone will send the images which it took to your computer using FTP. Leave this blank and the images will be saved on the SD card. Which you can insert into your computer after the drone is finished.

After setting all the different options a check settings view is showed. Here you can control all the settings one last time and calculate the waypoints the drone will fly. This looks as following:

<p float="left">
  <img src="./uploads/9485210901fb96a37fd59a0c14dba8de/image.png" width="48%" />
  <img src="./uploads/93d36fdbc2ed6da060466977129df044/image.png" width="48%" /> 
</p>

How the GPS cordinates are calculated can be found here: [calculate the different waypoints](Calculate waypoints).

After checking all the settings the drone flow can be started by pressing the `start` button. This will bring you to a new page with a log box and a few control buttons to control the drone. This looks as following:

![image](uploads/045b30fcd35359b17102464d13e89414/image.png)

### SD card research
The SD card research is used when the images are already taken. In this flow you start with selecting the folder where the images are in. They then get copied into the field application. After selecting the research you configure the detection settings. After this the detection process starts.

### Saving the results
After detecting the images the results are saved locally on the computer. You can then choose to upload the results to the server. Doing so creates a new session in the selected research. On the research platform a new session will be created in which the results can be found.

### Settings
In the field application there is a settings page. To open it you press on the cogwheel in the bottom right of the dashboard. On the settings page you can download the researches, aimodels and weights. There is also the possibility to logout and login with another user. The settings screen can be seen below:

![field_app_settings](uploads/4e937de702ef94fd77882f37f3068977/field_app_settings.png)

### Folder structure
The folder structure of the field application can be seen below. In the Field application there are six main folders. The source folders are src and public. The npm packages are saved in node_modules. The build, dist_electron and field_app_build folders are dist folders. When you build the app the field application executable will be put under dist_electron. Inside the source folder there are two folders for the UI. These are the views and components folder. The api calls to the server are saved under the api folder. The calls to the local database and other local actions are saved under actions. In assets you can find the background image for the login screen. The router is used to define new routes and redirect the user if necessary. In plugins you can find Vuetify, the frontend library the field application uses. The temporary data is saved in stores which can be found in the store folder.

![field_app_folder_structure](uploads/c891d6d40dbceef190c39f8619cf0400/field_app_folder_structure.png)

# Python server

The field application makes use of the python server to run the AI models and Drone scripts. For more information on this topic visit [The python server wiki page](Python server)