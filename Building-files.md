The Flower Power project exports two products: the field application & the drone app apk.

These two products are both build in Jenkins by using 3 build steps.   
The 3 build steps are
* Build droneapp apk
* Build python api.exe
* Build fieldapplication

After each build-step has finished a final step is added to copy the files to the NestJS public folder to enable downloading them.

On this page you'll read how these build-steps are configured and used.

[[_TOC_]]

## Droneapp apk

Building the droneapp apk consists of 4 important steps defined in the table below:

| Step nr. | Step name | Description |
| ------ | ------ | ------ |
| 1 | Remove existing key file | Removes the ``keys.xml`` if found in ``droneapp/app/src/main/res/values/keys.xml`` |
| 2 | Create new key file | Generates the new ``keys.xml`` file in ``droneapp/app/src/main/res/values/keys.xml`` and adds the DJI key data from the Jenkins environment variables. |
| 3 | Chmod gradle file | Chmod the ./gradlew file so it can be executed |
| 4 | Gradle build | Build the APK using the ./gradlew file |


## Python api.exe

Building the api.exe is a bit harder then building other files. The reason is that the api.exe needs to be build for windows, but this is normally not possible on a linux machine. To bypass this issue a docker container is spun up containing wine. ``Wine is not emulator`` can run windows based files on a linux machine. Building this .exe consists of 6 important steps 

| Step nr. | Step name | Description |
| ------ | ------ | ------ |
| 1 | Remove existing key file | Removes the ``keys.xml`` if found in ``droneapp/app/src/main/res/values/keys.xml`` |
## Field application setup

## Copy files