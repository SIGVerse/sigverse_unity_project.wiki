Virtual robots can be controlled by using SIGVerse and ROS (Robot Operating System).

This section describes examples using ROS.


# System Requirements

If you want to use ROS, prepare an Ubuntu environment and install ROS there.   
ROS communicates with Unity on Windows.   

The requirements for Windows can be found at [[here|Tutorial#System Requirements]].

The ROS requirement is that the OS is **Ubuntu 20.04** and ROS [Distribution](http://wiki.ros.org/Distributions) is **Noetic Ninjemys**.

![RobotOperationUsingROS](./images/RobotOperationUsingROS.png)


# Build Windows Environment

Please refer to [[here|Tutorial#System Requirements]] to build the Windows environment.  
After that, please build the following environment.

# Build Ubuntu Environment

Build Ubuntu environment as follows.  

## Using VMware

Instead of preparing an Ubuntu PC, you can use an Ubuntu virtual machine on Windows.   
However, in this case, it will be difficult to run tutorials using the GPU.   
Also note that using VMware requires a lot of computational resources.   
And the Docker may have problems coexisting with VMware. Please note this.

The procedure for building an Ubuntu environment using VMware is as follows.

1. Download VMware Workstation Player.  
https://my.vmware.com/web/vmware/downloads/info/slug/desktop_end_user_computing/vmware_workstation_player/17_0
1. Download the iso file of Ubuntu 20.04.4 LTS.  
http://releases.ubuntu.com/focal/
1. Launch VMware Workstation Player.
1. Click [Create a New Virtual Machine].
1. Use [Installer disc image file(iso):] and select ubuntu-20.04.x-desktop-amd64.iso.
1. Recommend to check "Store virtual disk as a single file" on Specify Disk Capacity window.
1. After you have finished creating the VM, adjust the memory and processors in the Virtual Machine Settings of VMware Workstation Player.  
And also set the settings to use the Enhanced keyboard.


## Install ROS Noetic Ninjemys
Run [the ROS Installation page](http://wiki.ros.org/noetic/Installation/Ubuntu) up to section 1.6.1 to install ROS.   
Then follow chapter 3 of the [ROS tutorial](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) to create a ROS workspace.


## Installation of required libraries (using shell scripts)
The following is a procedure for batch installation of libraries using a shell script.   
If this procedure is performed, the subsequent manual installation steps are not necessary.   
We have confirmed the operation with the standard installation of ROS Noetic.   
Therefore, if the name of the ROS workspace is not catkin_ws, it will not install properly.   
Please use with caution.
```sh
wget https://raw.githubusercontent.com/SIGVerse/docker-ros/main/noetic/sigverse_setup.sh
chmod +x sigverse_setup.sh
./sigverse_setup.sh
source ~/.bashrc
```

## Installation of required libraries (manual)

### Add commands to .bashrc.
Add "  /catkin_ws/devel/setup.bash" to .bashrc to simplify subsequent commands.   
Be careful if you manage multiple ROS workspaces.
```sh
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### Install ROSBridge_suite
Start the terminal and execute the following command.
```sh
sudo apt-get install ros-noetic-rosbridge-server
```


### Install Mongo C driver
In the terminal, execute the following command:
```sh
cd ~/Downloads
wget https://github.com/mongodb/mongo-c-driver/releases/download/1.4.2/mongo-c-driver-1.4.2.tar.gz
tar zxvf mongo-c-driver-1.4.2.tar.gz
cd mongo-c-driver-1.4.2
./configure
make
sudo make install
```

### Install Mongo C++ driver
In the terminal, execute the following command:
```sh
cd ~/Downloads
wget https://github.com/mongodb/mongo-cxx-driver/archive/r3.0.3.tar.gz
tar zxvf r3.0.3.tar.gz
cd mongo-cxx-driver-r3.0.3/build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DLIBMONGOC_DIR=/usr/local -DLIBBSON_DIR=/usr/local ..
sudo make EP_mnmlstc_core
make
sudo make install
```

### Install gnome-terminal
If gnome-terminal is not installed, please install it.
```sh
sudo apt install gnome-terminal
```
### sigverse_ros_bridge settings
In the terminal, execute the following command:
```sh
cd ~/catkin_ws/src
git clone https://github.com/SIGVerse/sigverse_ros_package.git
cd ..
catkin_make
```


### Install TurtleBot3 Packages

Install ROS packages to use [Turtlebot3](http://wiki.ros.org/turtlebot3).   
```sh
sudo apt install ros-noetic-rgbd-launch
sudo apt install ros-noetic-gmapping
sudo apt install ros-noetic-turtlebot3*
```
### Install PR2 Package
Install the PR2 packages with the following command to use the PR2.
```sh
sudo apt-get install ros-noetic-pr2*

cd $ROS_ROOT/../prosilica_camera
sudo mkdir plugins
sudo cp nodelet_plugins.xml plugins/
```

# Execute Example Scenes with ROS
## Unity Scene Execution

Before running the Unity example scene, you need to set the IP address for ROS on Unity.

1. Check the IP address of the Ubuntu side.   
Execute the following command in Ubuntu side to check the IP address.
```sh
hostname -I
```
2. Open the SIGVerse project in Unity.
3. Click [SIGVerse]-[SIGVerse Settings] in the Unity menu to open the SIGVerse settings window.
4. Enter the IP address of Ubuntu side in [Config file Settings]-[Rosbridge IP].   
(You can also change [Rosbridge Port] and [SIGVerse Bridge Port] in the same way.)

![SIGVerseSettings](./images/SIGVerseSettings.png)

The Unity scene is executed as follows:
1. Double-click [Assets/SIGVerse/ExampleScenes/xxxxx/yyyyy(.unity)] on the [Project] tab to open the target scene.
1. Click the play button at the top center of the Unity to play the scene.

## Example Scenes

* [[(TurtleBot3) Grasp by Keyboard|TurtleBot3_Grasp-by-Keyboard]]
* [[(TurtleBot3) Grasp Automatically|TurtleBot3_Grasp-Automatically]] #darknet_ros(YOLO)
* [[(TurtleBot3) SLAM|TurtleBot3_SLAM]]
* [[(TurtleBot3) Recognize Human Pointing|TurtleBot3_Recognize-Human-Pointing]]
* [[(PR2) Operate with Keyboard|PR2_Operate-with-Keyboard]]
* [[(HSR) Operate with Keyboard|HSR_Operate-with-Keyboard]]
* [[(HSR) Cleanup Task|HSR_Cleanup-Task]]
* [[(HSR) Cleanup Task using Cloud and VR|HSR_Cleanup-Task-using-Cloud-and-VR]] #Cloud, VR
* [[(HSR) Cleanup Task using Cloud and VR with Playback function|HSR_Cleanup-Task-using-Cloud-and-VR-with-Playback-Function]] #Cloud, VR
* ~~[[(HSR) Cleanup Task using Cloud and VR (PUN2 & SteamVR)|HSR_Cleanup-Task-using-Cloud-and-VR_PunSteamVR]]~~ #Cloud, VR
* ~~[[(HSR) Cleanup Task using Cloud and VR with Playback Function (PUN2 & SteamVR)|HSR_Cleanup-Task-using-Cloud-and-VR-with-Playback-Function_PunSteamVR]]~~ #Cloud, VR
* [[(TIAGo) Operate with Keyboard|TIAGo_Operate-with-Keyboard]]
* [[(TIAGo) Cleanup Task|TIAGo_Cleanup-Task]]
