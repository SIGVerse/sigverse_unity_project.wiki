# Grasping with TurtleBot3 by keyboard

TurtleBot3 has OpenManipulator.

Please refer to [here](http://emanual.robotis.com/docs/en/platform/turtlebot3/manipulation/#manipulation) for the specifications of Open Manipulator.   
Please refer to [here](https://www.stereolabs.com/zed-mini/) for camera specifications.

## Startup Procedure

Start the Ubuntu side and then the Windows side.

### Ubuntu side startup procedure

Open a new terminal and run the following command:
```sh
roslaunch sigverse_turtlebot3_open_manipulator grasping_teleop_key.launch
```

### Windows side startup procedure

Start the [Assets/SIGVerse/ExampleScenes/Turtlebot3/OpenManipulator(.unity)] scene with reference to [[here|ROS1_Tutorial-using-ROS#unity-scene-execution]].


## Run

You can control TurtleBot3 by keyboard operation on the grasping_teleop_key.launch terminal.
  * Check the terminal for details of the operation.
  * Because of the high image processing load, the robot's camera image transmission interval is set to 1000 [ms].    
(If you want to shorten the sending interval, please reduce the Sending Interval of the ZEDMiniPubCameraImageController attached to turtlebot3_with_open_manipulator/RosBridgeScripts)

If you want to finish, stop the Unity side and then the ROS side.


Ubuntu side (The details may differ from the latest version)
![TurtleBot3GraspTeleopUbuntu](ROS1/images/ROS1_TurtleBot3GraspTeleopUbuntu.png)

Windows side (The details may differ from the latest version)
![TurtleBot3GraspTeleopWindows](ROS1/images/ROS1_TurtleBot3GraspTeleopWindows.png)

---
**Reference Video**  
[![Movie](https://img.youtube.com/vi/D2m6CGQXjwI/0.jpg)](https://www.youtube.com/watch?v=D2m6CGQXjwI)
