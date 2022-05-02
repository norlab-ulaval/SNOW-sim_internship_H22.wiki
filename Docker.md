<br/>

[SSIM-Sim](https://norlab.youtrack.cloud/issues?q=project:%20%7B%F0%9D%94%96%20SNOW-sim%7D) (Youtrack)&nbsp; • &nbsp;[SNOW](https://norlab.ulaval.ca/research/snow/) (WebSite)&nbsp; • &nbsp;[isabelleysseric](https://hub.docker.com/u/isabelleysseric) (Docker Hub)&nbsp; • &nbsp;[SNOW-sim](https://github.com/norlab-ulaval/SNOW-sim_internship_H22) (GitHub)&nbsp; • &nbsp;[Wiki SNOW-sim](https://github.com/isabelleysseric/SNOW-sim_internship_H22/wiki) (Wiki) 

<br/>

After finding the ideal simulator for our research laboratory, we had to deploy it. On this page you will find all the necessary information on the images of Gazebo Ignition (Fortress version) in order to be able to install it in a Docker environment or directly on your computer with the bash files.

<br/>
<br/>
<br/>
<br/>
<p align="center">
  <img src="https://k21academy.com/wp-content/uploads/2021/04/ezgif.com-gif-maker-1.gif" />
</p>
<p align="center">
  Figure: Docker from K21Academy website  
</p> 

<br/>
<br/>

## Github repositories

* [Gazebo-Ignition](https://github.com/norlab-ulaval/SNOW-sim_internship_H22/tree/main/Docker/Docker-Ignition)  
* [Docker-compose-ignition](https://github.com/norlab-ulaval/SNOW-sim_internship_H22/tree/main/Docker/Docker-compose-ignition)  
* [Scripts bash](https://github.com/norlab-ulaval/SNOW-sim_internship_H22/tree/main/Docker/Scripts)

<br/>
<br/>

The Gazebo-Ignition folder is an image of the binary installation of Gazebo Ignition without the ROS integration and the Docker-compose-ignition folder contains the images of its source installation plus the ROS2 integration and the bridge for the ROS1 integration Noetic. 

<br/>
<br/>

## Supports

In this folder you have several installation methods (Binary or Source) but also several versions of Ubuntu (18.04 or 20.04) or several versions of Gazebo Ignition (Fortress or others).  
  
Currently, there is Gazebo Ignition (Fortress) on Ubuntu 20.04 but you have a choice with the installation (Binary or Source).

<br/>
<br/>


**Plateform** 
- Ubuntu 20.04 (Focal)  

<br/>

**Gazebo Ignition Versions**
- Fortress  

<br/>

**Installations Type**
- Binary  
- Source  

<br/>
<br/>

## Ressources

GeeksforGeeks: [Somes tutorials for Docker](https://www.geeksforgeeks.org/docker-user-instruction/?ref=lbp)  

Docker Docs: [Get Started - Part 2: Sample application](https://docs.docker.com/get-started/02_our_app/)  
Docker Docs: [Docker Desktop for Linux (Beta)](https://docs.docker.com/desktop/linux/)  

DockerHub: [hello-world](https://hub.docker.com/_/hello-world)  
DockerHub [gazebo Official image](https://hub.docker.com/_/gazebo)
DockerHub: [naokitakahashi12/ignition](https://hub.docker.com/r/naokitakahashi12/ignition)  

Github: Gazebo Ignition tooling - [gzdev](https://github.com/ignition-tooling/gzdev)  
Github: [NaokiTakahashi12/docker-ignition-robotics](https://github.com/NaokiTakahashi12/docker-ignition-robotics)  

<br/>
<br/>

## Tutorials

[How to Get Started with Docker](https://www.youtube.com/watch?v=iqqDU2crIEQ)  

<br/>
<br/>

## Instructions

**Step 1**: Download the folder <code>docker-ignition</code>

```shell
sudo git clone https://github.com/norlab-ulaval/SNOW-sim_internship_H22/tree/main/DOCKER_Ignition.git
```

<br/>

**Step 2**: Extract it on <code>/home/user/</code>

```shell
unzip docker-ignition.zip
```

<br/>

**Step 3**: Build all containers from the folder <code>docker-ignition</code>

```shell
cd /home/user/docker-ignition/
make build
```

<br/>

**Step 4**: Build a specific container, for example here: <code>binary/focal/fortress</code>

```shell
cd /home/user/docker-ignition/
make fortress-focal
```

<br/>
<br/>

## Create an application in Docker

Link: [GeeksforGeeks - Intrduction to Docker](https://www.geeksforgeeks.org/introduction-to-docker/?ref=gcse)  
Link: [Docker tutorial - DockerHub](https://jsta.github.io/r-docker-tutorial/04-Dockerhub.html)  

<br/>

**My Variables**:
```shell
<user>: Norlab
<image name>: python-test
<image ID>: 8ddf308587b2
<tag>: latest
<DockerHub username>: isabelleysseric 
```

<br/>
<br/>
  
**Create a Docker container**:
<br/>
  
*Step 1*: Create a folder with 2 files  
```shell
gedit /home/<user>/Dockerfile
gedit /home/<user>/main.py
```

<br/>
  
*Step 2*: Create a Docker image  
```shell
docker build -t <image name> .
```

<br/>
  
*Step 3*: Run the Docker image  
```shell
docker run <image name>
```

<br/>
  
*Step 4*: See list Docker images  
```shell
docker images
```

<br/>
<br/>

**Push on Docker Hub**:

<br/>
  
*Step 5*: Login on Hub Docker
```shell
docker login
docker login -u <username>
focker login -u <username> -p <password>
```

<br/>

*Step 6*: Create Repository on Hub Docker
Link: https://hub.docker.com/repositories

<br/>

*Step 6*: Tag your image
```shell
docker tag <image ID> <DockerHub username>/<image name>:<tag>
```
<br/>

*Step 7*: Push your image to Docker Hub repository
```shell
docker push <DockerHub username>/<image name>
```

<br/>
<br/>  
  
**Load/Save from Docker Hub**:

<br/>
  
*Step 8*: Fetch the image from Docker Hub
```shell
docker rmi -f <image ID>
```

<br/>
  
*Step 8*: Run the image from Docker Hub
```shell
docker run <DockerHub username>/python-test
```

<br/>
  
*Step 9*: Save the Docker image
```shell
docker save <image name> > <image name>.tar
```

<br/>
  
*Step 10*: Load the Docker container from the archived taf file
```shell
docker load --input <image name>.tar
```

<br/>
<br/>
<br/>
<br/>

<p align="center">
  <img src="https://c.tenor.com/TsJCldWFq3IAAAAC/troubleshooting-it-admin.gif" />  
</p>
<p align="center">
  Figure: troubleshooting-it-admin from Tenor site
</p> 

<br/>
<br/>

## Troubleshooting for Docker

Hello, during my project to create a Docker container for the Gazebo Ignition simulator (Fortress version) I had some problems and found some solutions. Some solutions solved my problems, others not completely so if you have better solutions or other problems that you have solved and that you would like to share, do not hesitate to share them I will add them to the list.  
  
<br/>

Thank you for your contribution and hoping that this section can help you too.  
  
<br/>
<br/>
  
```diff 
- PROBLEM 1: Docker login  
```

[Link](https://stackoverflow.com/questions/42787779/docker-login-error-storing-credentials-write-permissions-error)  

**Problem**:  

```shell
docker login
```

**Solution**: delete the file config.json from /home/user/.docker/ on your desktop.  

```shell
rm -R /home/<user>/.docker/config.json
docker login
```

<br/>

```diff 
- PROBLEM 2: Docker login  
```

[Link](https://github.com/docker/docker-credential-helpers/issues/102)  

**Problem**: 

```shell
sudo docker login
Error saving credentials: error storing credentials - err: exit status 1, out: `pass not initialized: exit status 1: Error: password store is empty. Try "pass init".`
```

**Solution**:  

```shell
wget https://github.com/docker/docker-credential-helpers/releases/download/v0.6.0/docker-credential-pass-v0.6.0-amd64.tar.gz  
unpack tar -xf docker-credential-pass-v0.6.0-amd64.tar.gz  
docker-credential-pass  
apt install gpg pass  
gpg --generate-key  
pass init <gpg-id>
pass insert docker-credential-helpers/docker-pass-initialized-check  
docker-credential-pass list  
nano ~/.docker/config.json
"credsStore": "pass"
docker login
```

<br/>

```diff 
- PROBLEM 3: WARNING: apt does not have a stable CLI interface. Use with caution in scripts.  
```
  
**Problem**: 

```shell
apt install python
WARNING: apt does not have a stable CLI interface. Use with caution in scripts.  
```

**Solution**:  

```shell
RUN apt-get install python
```

<br/>

```diff 
- PROBLEM 4: debconf: delaying package configuration, since apt-utils is not installed  
```

[Link](https://github.com/phusion/baseimage-docker/issues/319)  

**Problem**: 

```shell
debconf: delaying package configuration, since apt-utils is not installed
```

**Solution**:  

```shell
apt-get install apt-utils
```

<br/>

```diff 
- PROBLEM 5: gpg: can't connect to the agent: No such file or directory   
```  

**Problem**: 

```shell
gpg: failed to start agent '/usr/bin/gpg-agent': No such file or directory
gpg: can't connect to the agent: No such file or directory
```

**Solution**:  

```shell
apt-get install gpg-agent
```

<br/>

```diff 
- PROBLEM 6: E: Unable to locate package –yes  
```  

**Problem**: 

```shell
–assume-yes
E: Unable to locate package –yes
```

**Solution**: check for the first symbole

```shell
-assume-yes
```

<br/>

```diff 
- PROBLEM 7: qt.qpa.xcb: could not connect to display 
```  

**Problem**: 

```shell
sudo docker run -it <myimage>
root@ ign gazebo shapes.sdf

Got keys from plugin meta data ("xcb")
QFactoryLoader::QFactoryLoader() checking directory path "/usr/bin/platforms" ...
loaded library "/usr/lib/x86_64-linux-gnu/qt5/plugins/platforms/libqxcb.so"
qt.qpa.xcb: could not connect to display 
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.

Available platform plugins are: eglfs, linuxfb, minimal, minimalegl, offscreen, vnc, xcb.

[Err] [Server.cc:109] Failed to find world []
```

**Solution**:  It's not perfect, so if you have better, tell me please.

```shell
ENV QT_DEBUG_PLUGINS=1
```
Or 
```shell
ENV DEBIAN_FRONTEND=noninteractive
…
ENV DEBIAN_FRONTEND=teletype

```

<br/>

```diff 
- PROBLEM 8 : dpkg-preconfigure: unable to re-open stdin  
```  

**Problem**: 

```shell
dpkg-preconfigure: unable to re-open stdin
```

**Solution**:  

```shell
# Use baseimage-docker's init system after your ENV and before your RUN
CMD ["/sbin/my_init"]
```

<br/>

```diff 
- PROBLEM 9 : Warning: apt-key output should not be parsed
```  

**Problem**: 

```shell
Warning: apt-key output should not be parsed (stdout is not a terminal)
```

**Solution**:  

```shell
RUN apt-get 
```

<br/>

```diff 
- PROBLEM 10 : pybind11 is missing: Python interfaces are disabled
```  

**Problem**: 

```shell
--- stderr: ignition-math6
CMake Warning at /ign_ws/install/share/cmake/ignition-cmake2/cmake2/IgnConfigureBuild.cmake:55 (message):
   CONFIGURATION WARNINGS:
   -- pybind11 is missing: Python interfaces are disabled.
Call Stack (most recent call first):
  CMakeLists.txt:101 (ign_configure_build)
---
```

**Solution**:  I don't have the solution yet  

<br/>

```diff 
- PROBLEM 11: Missing dependency [pxr]
```  

**Problem**: 

```shell
--- stderr: sdformat12
CMake Warning at /ign_ws/install/share/cmake/ignition-cmake2/cmake2/IgnConfigureBuild.cmake:55 (message):
   CONFIGURATION WARNINGS:
   -- Skipping component [usd]: Missing dependency [pxr].
      ^~~~~ Set SKIP_usd=true in cmake to suppress this warning.
   
Call Stack (most recent call first):
  CMakeLists.txt:122 (ign_configure_build)
--- 
```

**Solution**:  I don't have the solution yet 

<br/>

```diff 
- PROBLEM 12: Missing dependency [DART]
```  

**Problem**: 

```shell
 --- stderr: ignition-physics5
CMake Warning at /ign_ws/install/share/cmake/ignition-cmake2/cmake2/IgnUtils.cmake:197 (find_package):
  Found package configuration file:

    /usr/share/dart/cmake/DARTConfig.cmake

  but it set DART_FOUND to FALSE so package "DART" is considered to be NOT
  FOUND.
Call Stack (most recent call first):
  CMakeLists.txt:68 (ign_find_package)


CMake Warning at /ign_ws/install/share/cmake/ignition-cmake2/cmake2/IgnConfigureBuild.cmake:55 (message):
   CONFIGURATION WARNINGS:
   -- Skipping component [dartsim]: Missing dependency [DART] (Components: collision-bullet, collision-ode, utils, utils-urdf).
      ^~~~~ Set SKIP_dartsim=true in cmake to suppress this warning.
   
Call Stack (most recent call first):
  CMakeLists.txt:100 (ign_configure_build)
---
```

**Solution**:  I don't have the solution yet 

<br/>


```diff 
- PROBLEM 13: Missing dependency [OptiX]
```  

**Problem**: 

```shell
Starting >>> ignition-rendering6
--- stderr: ignition-rendering6
CUDA_TOOLKIT_ROOT_DIR not found or specified
CMake Warning at /ign_ws/install/share/cmake/ignition-cmake2/cmake2/IgnConfigureBuild.cmake:55 (message):
   CONFIGURATION WARNINGS:
   -- Skipping component [optix]: Missing dependency [OptiX].
      ^~~~~ Set SKIP_optix=true in cmake to suppress this warning.
   
Call Stack (most recent call first):
  CMakeLists.txt:170 (ign_configure_build)
---
```

**Solution**:  I don't have the solution yet 

<br/>

```diff 
- PROBLEM 14 : Could not find a package configuration file provided by "..." 
```  

**Problem**: 

```shell
 --- stderr: ignition-sensors6
CMake Warning at /ign_ws/install/lib/cmake/ignition-rendering6/ignition-rendering6-config.cmake:195 (find_package):
  By not providing "Findignition-rendering6-ogre2.cmake" in CMAKE_MODULE_PATH
  this project has asked CMake to find a package configuration file provided
  by "ignition-rendering6-ogre2", but CMake did not find one.

  Could not find a package configuration file provided by
  "ignition-rendering6-ogre2" (requested version 6.3.1) with any of the
  following names:

    ignition-rendering6-ogre2Config.cmake
    ignition-rendering6-ogre2-config.cmake

  Add the installation prefix of "ignition-rendering6-ogre2" to
  CMAKE_PREFIX_PATH or set "ignition-rendering6-ogre2_DIR" to a directory
  containing one of the above files.  If "ignition-rendering6-ogre2" provides
  a separate development package or SDK, be sure it has been installed.
Call Stack (most recent call first):
  /ign_ws/install/share/cmake/ignition-cmake2/cmake2/IgnUtils.cmake:197 (find_package)
  CMakeLists.txt:69 (ign_find_package)
---
```

**Solution**:  I don't have the solution yet 

<br/>


