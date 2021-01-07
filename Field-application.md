On this wiki page you can read what the Field application is and how it fits into the Flower Power project.

[[_TOC_]]

## Electron
For the Flower Power project the field application was created using Electron. Electron has several advantages compared to other desktop application frameworks:

- Electron actually renders a web page, which is just HTML, CSS and Javascript
- Since it renders a webpage it is possible to use web frameworks like Vue
- Electron is cross-platform compatible

As you can see in the diagram below Electron consists of windows and a main / browser process. This main process has access to the nodejs runtime environment. The window, which is the UI, doesn't have access to the environment. Instead it communicates with the main process using IPC. In the main process it is possible to use APIs native to the operating system. Using the IPC it is possible to use native APIs in the window.

![electron](uploads/608870323cfb0146a03961caeb3f2a17/electron.png)

## Vue
The research platform uses Vue. To make the field application integrate more with the project it was also developed in Vue.

## The application

### Drone research

### SD card research

### Saving the results

### Settings