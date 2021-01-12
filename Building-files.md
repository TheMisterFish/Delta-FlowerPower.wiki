The Flower Power project exports two products: the field application & the drone app apk.

These two products are both build in Jenkins by using 3 build steps.   
The 3 build steps are
* Build droneapp apk
* Build python api.exe
* Build fieldapplication

After each build-step has finished a final step is added to copy the files to the NestJS public folder to enable downloading them.

On this page you'll read how these build-steps are configured and used.

[[_TOC_]]

> The Jenkinsfile which contains the build steps can be found [here](https://git.fhict.nl/I382949/flowerpower/-/blob/master/Jenkinsfile).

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
| 1 | Create docker container | Creates a docker container based on the ``cdrx/pyinstaller-windows`` docker image. |
| 2 | Chmod the fieldapp_entrypoint.sh | Enabled the execution of the fieldapp_entrypoint.sh |
| 3 | Copy files to container | Copy all the source files from field_application to the new made container |
| 4 | Commit the copy | Commit the copy so the files are in the new build container |
| 5 | Run made container | Run the newly made container with fieldapp_entrypoint.sh as entrypoint |
| 6 | Copy files from container | Copy the files from the new made container to the original source files |

The python build container is removed in the ``post/always`` build step of the Jenkins file. 

## Field application setup

Building the field application is a bit easier then the previous build steps. The reason for this is that Electron is a cross-platform framework which allows to build windows packages on a linux machine. Since it's a bit easier, there also less steps. In total there are 3 important steps which you can see in the table below:

| Step nr. | Step name | Description |
| ------ | ------ | ------ |
| 1 | write .env file | write's the .env file which contains the production variables |
| 2 | npm install --force | install required node modules |
| 3 | npm run electron:winbuild | build the field application as a unpacked folder and a setup.exe |

## Copy files

To enable downloading the files we need to copy the build files to the NestJS public folder. This is done in the ``copy`` build-step. This step will try/catch 4 different steps. In the table down below you'll read which steps are tried:


| Step nr. | Step name | Description |
| ------ | ------ | ------ |
| 1 | Try to make builds folder | Creates the /builds folder in ``./nestjs/public/files/`` with a -p flag |
| 2 | Try to zip unpacked folder | Tries to convert the field app unpacked folder to a zip file and move it to NestJS builds folder |
| 3 | Try moving the setup.exe | Tries to copy the setup.exe of the field app to the NestJS builds folder |
| 4 | Try moving APK file | Tries to copy the drone-app.apk from ``./droneapp/app/build/outputs/apk/release/`` to the NestJS builds folder |