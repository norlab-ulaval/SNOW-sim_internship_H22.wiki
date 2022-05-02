<br/>

[SSIM-Sim](https://norlab.youtrack.cloud/issues?q=project:%20%7B%F0%9D%94%96%20SNOW-sim%7D) (Youtrack)&nbsp; • &nbsp;[SNOW](https://norlab.ulaval.ca/research/snow/) (WebSite)&nbsp; • &nbsp;[isabelleysseric](https://hub.docker.com/u/isabelleysseric) (Docker Hub)&nbsp; • &nbsp;[SNOW-sim](https://github.com/norlab-ulaval/SNOW-sim_internship_H22) (GitHub)&nbsp; • &nbsp;[Wiki SNOW-sim](https://github.com/isabelleysseric/SNOW-sim_internship_H22/wiki) (Wiki) 

<br/>

After finding some interesting simulators for our research lab, we had to test them. On this page you will find all the information you need to get started with the Gazebo Ignition simulator (Fortress version). These documents will help you to install it but also to design some models and worlds for it.  

Below you have a section with the problems I encountered during the installation and some solutions. Please feel free to contact me if you have any other issues that you have resolved that you would like to share as well.

<br/>

<p align="center">
  <img src="https://steamcdn-a.akamaihd.net/steam/apps/957050/extras/Ultra_Off-Road_Update__5_-_DT_Small2.gif?t=1553339088" />  
</p>

<p align="center">
  Figure: Off-Road simulator with Unity physics engine  
</p> 

<br/>
<br/>

## Github repositories
- [Script](https://github.com/norlab-ulaval/SNOW-sim_internship_H22/tree/main/Simulators/Ignition/scripts) bash
- [Worlds-Models](https://github.com/norlab-ulaval/SNOW-sim_internship_H22/tree/main/Simulators/Ignition/Worlds-Models): Worlds or Model for run
- [Fuel](https://github.com/norlab-ulaval/SNOW-sim_internship_H22/tree/main/Simulators/Ignition/Fuel): Worlds or Model from Fuel API

<br/>
<br/>

## Ressources 
[Gazebo Ignition Simulator](https://github.com/norlab-ulaval/SNOW-sim_internship_H22/tree/main/Simulators/Ignition) is an open-source robotics simulator.  
The link for Gazebo ignition simulator [here](https://ignitionrobotics.org/) and for the Gazebo Ignition Fuel API [here](https://app.ignitionrobotics.org/dashboard).  
For more information on SDF format, it's [here](http://sdformat.org/spec?ver=1.9&elem=sdf) or URDF format, it's [here](http://wiki.ros.org/urdf).  

<br/>

<p align="center">
  <img src="https://avatars.githubusercontent.com/u/54328646?s=280&v=4" alt="Gazebo Ignition Logo" />  
</p>

<br/>
<br/>

## Tutorials

- Documentation: [Gazebo Tutorials](https://classic.gazebosim.org/tutorials?cat=connect_ros)  
- Documentation: Ignition Gazebo API reference 6.0.0 [Ignition Gazebo tutorials](https://gazebosim.org/api/gazebo/6.0/tutorials.html)  
- Github & SDF files: [ignitionrobotics/ign-gazebo tutorials](https://github.com/ignitionrobotics/ign-gazebo/tree/ign-gazebo6/tutorials)  
- Github & SDF files: [ignitionrobotics/ign-gazebo examples](https://github.com/ignitionrobotics/ign-gazebo/tree/ign-gazebo6/examples)  
- Documentation: [Setting-up a robot simulation](https://docs.ros.org/en/foxy/Tutorials/Simulators/Ignition/Setting-up-a-Robot-Simulation-Ignition.html) with Ignition Gazebo and ROS
- Documentation & Videos: [Ignition Fortress Tutorials](https://gazebosim.org/docs/fortress/tutorials)
- Videos: [Fortress demos! Ignition Community Meeting (September 2021)](https://www.youtube.com/watch?v=VwzGJDHkW8A)  

<br/>
<br/>

<p align="center">
  <img src="https://cdn.akamai.steamstatic.com/steam/apps/957050/extras/Ultra_Off-Road_Simulator_2019_Alaska_-_Sep1.gif?t=1558101597" />  
</p>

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

## Troubleshooting for Ignition

Hello, during my project I installed and tested on the Gazebo Ignition simulator (Fortress version) I had some problems and found some solutions. Some solutions solved my problems, others not completely so if you have better solutions or other problems that you have solved and that you would like to share, do not hesitate to share them I will add them to the list.  
  

Thank you for your contribution and hoping that this section can help you too.  
  
<br/>
<br/>
  
```diff 
- PROBLEM 1: The following signatures couldn't be verified because the public key is not available 
```

[Link](https://answers.ros.org/question/325039/apt-update-fails-cannot-install-pkgs-key-not-working/)  

**Problem**:  

```shell
W: Failed to fetch http://security.ubuntu.com/ubuntu/dists/focal-security/InRelease  Temporary failure resolving 'security.ubuntu.com'
W: Failed to fetch http://packages.osrfoundation.org/gazebo/ubuntu-stable/dists/focal/InRelease  Temporary failure resolving 'packages.osrfoundation.org'
W: Some index files failed to download. They have been ignored, or old ones used instead. 
```

**Solution**:   

```shell
sudo apt-key del 421C365BD9FF1F717815A3895523BAEEB01FA116
# add the new key
sudo -E apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt clean && sudo apt update
sudo apt install

```

<br/>
<br/>

```diff 
- PROBLEM 2: … packages can be upgraded  
```

**Problem**: 

```shell
8 packages can be upgraded. Run 'apt list --upgradable' to see them.
```

**Solution**:  

```shell
apt list --upgradable
sudo apt-get --only-upgrade install <package>
sudo apt-get update
```

<br/>
<br/>

```diff 
- PROBLEM 3: After this operation, … disk space will be used  
```

[Link](https://askubuntu.com/questions/174089/after-an-upgrade-why-is-much-more-disk-space-used-than-apt-gets-estimate)  

**Problem**: 

```shell
Need to get 8,941 kB of archives.
After this operation, 16.4 kB disk space will be used.
```

**Solution**:  

```shell
# Option 1: Clean up packages and installation script in /var/cache/apt/archives/
apt-get clean 
# Option 2: Clean outdated deb packages, less clean
apt-get autoclean
# Option 3: Remove orphaned packages that are no longer needed from the system, but don't purge them, use the --purge option with the command for this.
apt-get autoremove
```

<br/>
<br/>

```diff 
- PROBLEM 4: The script … in … which is not on PATH  
```

[Link](https://stackoverflow.com/questions/58051467/fixing-path-for-python-libraries-using-bash)  

**Problem**: 

```shell
WARNING: The scripts py.test and pytest are installed in '/home/isabelleysseric/.local/bin' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
```

**Solution**:  

```shell
export PATH=/Users/<you>/Library/Python/3.8/bin:$PATH
```

<br/>
<br/>

```diff 
- PROBLEM 5: Could not resolve proxy  
```  

[Link](https://stackoverflow.com/questions/50996912/could-not-resolve-proxy-git-clone/51016837)  
**Problem**: 

```shell
fatal: unable to access '...': Could not resolve proxy: proxypwd@proxy.server.com  
```

**Solution**:  

```shell
git config --global https.proxy ""
git config --global http.proxy ""
export http_proxy=""
export https_proxy=""
export all_proxy=""
```

<br/>
<br/>

```diff 
- PROBLEM 6: Unable to install ROS Melodic on Ubuntu 20.04  
```  

[Link](https://stackoverflow.com/questions/61960105/unable-to-install-ros-melodic-on-ubuntu-20-04)  

**Problem**: 

```shell
E: Unable to locate package ros-melodic-desktop-full  
```

**Solution**: 

```shell
ROS has a strict versioning scheme that aligns with different versions of Ubuntu. 
Ubuntu 14 (aka Trusty) == ROS Indigo
Ubuntu 16 (aka Xenial) == ROS Kinetic
Ubuntu 18 (aka Bionic) == ROS Melodic
Ubuntu 20 (aka Focal)  == ROS Noetic
Remplacer: sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
Par:       sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu bionic main" > /etc/apt/sources.list.d/ros-latest.list'
```

<br/>
<br/>

```diff 
- PROBLEM 7: Ubuntu 20.04 does not recognize the second monitor (or Ruby 2.7 crash)  
```     

[Link](https://askubuntu.com/questions/1230924/ubuntu-20-04-does-not-recognize-second-monitor)  

**Problem**: 

```shell
Ruby 2.7 crash
Ubuntu 20.04 does not recognize second monitor
```

**Solution**:  

```shell
sudo apt update && sudo apt upgrade -y
sudo ubuntu-drivers autoinstall
```

<br/>
<br/>

```diff 
- PROBLEM 8: There was an error creating the child process for this terminal. Permission denied  
```  

[Link](https://askubuntu.com/questions/1305349/terminal-error-there-was-an-error-creating-the-child-process-for-this-terminal)  

**Problem**:  I create a bash file and I try to run it.  

**Solution 1**: I have to give it a priority before running it.

```shell
sudo chmod 777 my_file
```

**Solution 2**:  

```shell
gnome-terminal \ 
--tab --working-directory=`pwd` --command "zsh -is eval './package.sh app1 $BRANCH'" \ 
--tab --working-directory=`pwd` --command "zsh -is eval 'sleep 75 && ./package.sh app2 $BRANCH'" \
```

<br/>
<br/>

```diff 
- PROBLEM 9 : Shell script   
```  

[Link](https://vitux.com/how-to-write-a-shell-script-in-ubuntu/)  

**Problem**: 

```shell
permission of the script
```

**Solution**:  

```shell
# Create a script (Put #!/bin/bash in 1st line), save it and close it
sudo gedit my_script.bash 
# Give it elevated permission to access it
sudo chmod 777 my_script.bash
# Run it
sudo ./my_script.bash
```

<br/>
<br/>

```diff 
- PROBLEM 10 : Why does "(base)" appear in front of my terminal prompt?    
```  

[Link](https://askubuntu.com/questions/1026383/why-does-base-appear-in-front-of-my-terminal-prompt)  

**Problem**: When I config conda  

```shell
source ~/.profile  ⟶ (base) ...@...

```

**Solution**:  

```shell
conda config --set auto_activate_base False
source ~/.bashrc
```

<br/>
<br/>

```diff 
- PROBLEM 11 : pip install bpy    
```  

[Link](https://blender.stackexchange.com/questions/169561/pip-install-bpy-not-working-lookuperror-unknown-encoding-future-fstrings)  

**Problem**: 

```shell
Collecting bpy Using cached https://files.pythonhosted.org/packages/18/40/f8166da0a9c7f33bd0a942e9b86e83bd9ab07d85aabff6ffb7e0b939c3cf/bpy-1.2.3.tar.gz Complete output from command python setup.py egg_info: Traceback (most recent call last): File "/usr/lib/python3.7/tokenize.py", line 397, in find_cookie codec = lookup(encoding) LookupError: unknown encoding: future_fstrings During handling of the above exception, another exception occurred: Traceback (most recent call last): File "<string>", line 1, in <module> File "/usr/lib/python3.7/tokenize.py", line 449, in open encoding, lines = detect_encoding(buffer.readline) File "/usr/lib/python3.7/tokenize.py", line 436, in detect_encoding encoding = find_cookie(second) File "/usr/lib/python3.7/tokenize.py", line 405, in find_cookie raise SyntaxError(msg) SyntaxError: unknown encoding for '/tmp/pip-install-g68ruj02/bpy/setup.py': future_fstrings ---------------------------------------- Command "python setup.py egg_info" failed with error code 1 in /tmp/pip-install-g68ruj02/bpy/
```

**Solution**:  

```shell
pip install future-fstrings
pip install bpy
```

<br/>
<br/>

```diff 
- PROBLEM 12 : Defaulting to user installation because normal site-packages is not writeable  
```  

[Link](https://stackoverflow.com/questions/59997065/pip-python-normal-site-packages-is-not-writeable)  

**Problem**: 

```shell
WARNING: Retrying (Retry(total=4, connect=None, read=None, redirect=None, status=None)) after connection broken by 'NewConnectionError('<pip._vendor.urllib3.connection.HTTPSConnection object at 0x7fa27b802b20>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution')': /simple/bpy/
```

**Solution**:  

```shell
python3 -m pip install [package_name]
```  

<br/>
<br/>

```diff 
- PROBLEM ... : ERROR: Could not build wheels for gazebo-scenario-plugins which use PEP 517 and cannot be installed directly    
```  

**Problem**: 

```shell
ERROR: Could not build wheels for gazebo-scenario-plugins which use PEP 517 and cannot be installed directly
```

**Solution**: I don't have the solution yet  

<br/>
<br/>

```diff 
- PROBLEM ... : Sorry, the application colcon has stopped unexpectedly  
```  

**Problem**: 

```shell
Sorry, the application colcon has stopped unexpectedly 
```

**Solution**: I don't have the solution yet  

<br/>
<br/>

```diff 
- PROBLEM ... : cmake --build build/ --target install    
```  

**Problem**: 

```shell
cmake --build build/ --target install  
```

**Solution**: I don't have the solution yet  

<br/>
<br/>

