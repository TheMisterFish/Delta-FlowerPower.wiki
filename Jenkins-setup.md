# Flower Power Jenkins

On this wiki page you will read about Jenkins and how to configure it and set it up for the Flower Power project.

In the Flower Power project, Jenkins is used to automate the building for the drone application (apk) and the python backend and field application front-end (python and electron). Furthermore Jenkins is used to test the nestjs application and deploy everything (on the master branch) using docker compose.

* [Files](#files)
* [Jenkinsfile](#jenkinsfile)
* [Installing Jenkins](#installing-jenkins)
  * [Installing android-sdk (linux)](#installing-android-sdk-(linux))
    * [Permissions](#permissions)
  * [Run Jenkins container](#run-jenkins-container)
  * [Give Jenkins permissions](#give-jenkins-permissions)
* [Jenkins configuration](#jenkins-configuration)
  * [Credentials](#credentials)
  * [Configuration](#configuration)
  * [Job set-up](#job-set-up)
* [Gitlab configuration](#gitlab-configuration)
* [Discord config](#discord-config)
  

![image](uploads/c9e03985674357961183228024646fcc/image.png)

# Files

The files used to set up Jenkins in a docker container can be found [here](https://git.fhict.nl/I382949/flowerpower/-/tree/master/documentation/jenkins). Here you see a table with each file and description for what it is used:

| File | Description |
| ------ | ------ |
| Dockerfile | Dockerfile containing instructions to setup the Jenkins container |
| gen_certs.sh | Bash script to generate self-assigned certificates |
| get-docker.sh | Bash script to install Docker on linux |
| plugin.txt | txt file with all plugins used in Flower Power Jenkins |

# Jenkinsfile

The Jenkinsfile, which can be found in the root of the project, contains the instructions that Jenkins will follow each time a commit is pushed to a branch. The Jenkinsfile contains instructions for the following parts of the project:

* Touch .env file so we can use the envirement variables
* Build droneapp APK
* Build field application (python part)
* Build field application (electron part)
* Zip and copy files to nestjs public folder
* NestJS API Tests
* Deploy (only on master)

# Installing Jenkins

Installing Jenkins is done using Docker. Inside the [``documentation/jenkins``](https://git.fhict.nl/I382949/flowerpower/-/tree/master/documentation/jenkins) folder you can find a Dockerfile. This dockerfile can be  build with the ``docker build .`` command. This will make the image with self assigned SSL certificates.

The reason Jenkins needs a self assigned SSL certificate is because otherwhise we cannot receive a webhook message from gitlab.

The dockerfile **should** install all the plugins needed to make Jenkins run smoothly. If this is not the case, the required plugins can be found in [''documentation/jenkins/plugins.txt''](https://git.fhict.nl/I382949/flowerpower/-/blob/master/documentation/jenkins/plugins.txt).

### Installing android-sdk (linux)

To install android-sdk on linux, follow these instructions:

```
# Install latest JDK
sudo apt install default-jdk

# install unzip if not installed yet
sudo apt install unzip

# get latest sdk tools - link will change. go to https://developer.android.com/studio/#downloads to get the latest one
cd ~
wget https://dl.google.com/android/repository/sdk-tools-linux-4333796.zip

# unpack archive
unzip sdk-tools-linux-4333796.zip

rm sdk-tools-linux-4333796.zip

mkdir android-sdk
mv tools android-sdk/tools
```

To make the ``sdkmanager`` command accacible as a root user run the following commands:

```
# Export the Android SDK path 
export ANDROID_HOME=$HOME/android-sdk
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools

# Fixes sdkmanager error with java versions higher than java 8
export JAVA_OPTS='-XX:+IgnoreUnrecognizedVMOptions --add-modules java.se.ee'
```
To test the sdkmanager run the following command:

```
sdkmanager --list
```

After making sure android-sdk is installed correctly and the sdkmanager command can be used, install the following packages:

```
 build-tools;28.0.3   | 28.0.3       | Android SDK Build-Tools 28.0.3  | build-tools/28.0.3/
  cmake;3.10.2.4988404 | 3.10.2       | CMake 3.10.2.4988404            | cmake/3.10.2.4988404/
  ndk;22.0.7026061     | 22.0.7026061 | NDK (Side by side) 22.0.7026061 | ndk/22.0.7026061/
  patcher;v4           | 1            | SDK Patch Applier v4            | patcher/v4/
  platform-tools       | 30.0.5       | Android SDK Platform-Tools      | platform-tools/
  platforms;android-28 | 6            | Android SDK Platform 28         | platforms/android-28/
  tools 
```

This can be done with the following command:

```sdkmanager "cmake;3.10.2.4988404"```

This will install the correct version of the package, do this for each package you need. 

##### Permissions

The Jenkins user needs to get read and write rights on the sdk folder. This can be done usin the following commands:

__Chance the group to jenkins__  
```chown jenkins:jenkins android-sdk/```

__Give the read write permissions for the group__  
```chmod g=rw -R android-sdk/```

### Run Jenkins container

To run the Jenkins container, run this command:

```docker run --name my_jenkins_ssl -d -p 443:4430 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock -v /home/android-sdk:/sdk:rw myjenkins_ssl```

> **!Important** Make sure the volumes are correct and that the android-sdk is installed in the ``/home/android-sdk`` folder.

## Give Jenkins permissions

After running Jenkins in a container it does not always have access to the main Docker container. Jenkins need this to spin the field-app build container for python. It is also needed in the deploy instructions for the master branch.

# Jenkins configuration

After installing Jenkins and having done the first login a bit of configuration is needed to make everything work.

### Credentials 

To add the gitlab credentials, go to `<jenkins url>/credentials/store/system/domain/_/`.

In here we will ad two new credentials, these are the API token credential and User/Password credential.

Press the `Add credentials` button and fill in the following for a user/password login:

![image](uploads/fb84348ac76f5a958dfff1af6d971785/image.png)

Press the `Add credentials` button agan and fill in the following for the api token login:

![image](uploads/4e3f1cf5bbc54992bfa5a049f2d12de2/image.png)

> **!Important** If you can not find the kind 'Gitlab API Token', make sure you have correctly installed all the needed plugins.

### Configuration

To configurate the default jenkins configuration go to `<jenkins url>/configure`. 

##### Global properties

The Global properties should contain the following items:

| Variable | Value |
| ------ | ------ |
| ANDROID_SDK_ROOT | /var/sdk |
| DJI_key | Personal DJI key (from DJI) |
| FLOWERPOWER_INITIAL_PASSWORD | some password |
| FLOWERPOWER_MONGO_PASSWORD | some password |
| FLOWERPOWER_MONGO_USERNAME | fp_admin |
| GIT_LFS_SKIP_SMUDGE | 1 |
| WEBHOOK_URL | Discord webhook url (for discord announcements) |

##### Gitlab

Under the Gitlab header create a new connection with the following values:  

| Variable | Value |
| ------ | ------ |
| Connection name | FHICT_GIT |
| Gitlab host URL | https://git.fhict.nl/ |
| Credentials | API Token credentials |

##### Android

Under the Android header add the SDK root as following:
```Android SDK root: /var/sdk```

### Job set-up

To create a new job press the `New item` button and select a `multibranch pipeline`. After this setup the following config:

##### General
![image](uploads/493a8755ad6a355b8fe9fc435232222a/image.png)

##### Branch source
![image](uploads/d81c2ecc94f8af6c0619bb2fb4e29af0/image.png)

##### Build Configuration
![image](uploads/b6ff014e6119e3fbf8822afab830dfcb/image.png)

##### Scan Multibranch Pipeline Triggers
![image](uploads/06490f91d74e69e727f0deee51c76d1d/image.png)

##### Orphaned Item Strategy
![image](uploads/6edd5b77f69c55b1ae678c5481786732/image.png)

> No other configuration is needed for a job.

# Gitlab configuration

Go to the project in gitlab and go to settings/webhooks. In here you want to make a new webhook with the following options:
![image](uploads/1ffd546051d7438214cb1868f62ca654/image.png)

> Note you need to generate a own webhook token and change the Jenkins url to your own Jenkins url.

# Discord config

To get build anouncements the project makes use of the discord plugin. To configure this in Discord you'll need admin rights on your channel.

If you have these you can simply right click on the channel, go to `` channel settings > intergrations > Webhooks ``. Here you can create a new webhook.

Copy the Webhook-link and paste it in the Jenkins Global properties under "WEBHOOK_URL".
