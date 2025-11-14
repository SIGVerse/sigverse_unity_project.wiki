# Grasping with TurtleBot3 automatically

This example is a simple example that automatically grasps an object.

TurtleBot3 has [OpenManipulator](http://emanual.robotis.com/docs/en/platform/turtlebot3/manipulation/#manipulation).

Object detection is performed using yolo_ros(YOLO).  

The outline of the operation is as follows.

1. Move the TurtleBot3 to the front of the target object by keyboard operation.
1. Move the TurtleBot3 so that the target object comes to the center of the color image.
1. Enter a number to specify the object to be grasped.


## Prerequisite

### YOLO_ROS Setup
Please set up the yolo_ros environment following the instructions [[here|yolo_ros-setup]].

## Startup Procedure

Start the Ubuntu side and then the Windows side.

### Ubuntu side startup procedure

Open a new terminal and run the following command:
```sh
ros2 launch sigverse_turtlebot3 grasping_auto_launch.py
```
### Windows side startup procedure

Start the [Assets/SIGVerse/ExampleScenes/Turtlebot3/OpenManipulator(.unity)] scene with reference to [[this page|Tutorial-using-ROS#unity-scene-execution]].


## Run

You can control TurtleBot3 by keyboard operation on the grasping_auto terminal.

  * Check the terminal for details of the operation.
  * Because of the high image processing load, the robot's camera image transmission interval is set to 1000 [ms].    
(If you want to shorten the sending interval, please reduce the Sending Interval of the ZEDMiniPubCameraImageController attached to turtlebot3_with_open_manipulator/RosBridgeScripts)

If you want to finish, stop the Unity side and then the ROS side.


Ubuntu side (The details may differ from the latest version)
![TurtleBot3GraspAutoUbuntu](./images/TurtleBot3GraspAutoUbuntu.png)

Windows side (The details may differ from the latest version)
![TurtleBot3GraspAutoWindows](./images/TurtleBot3GraspAutoWindows.png)

Windows side (grasped "clock") (The details may differ from the latest version)
![TurtleBot3GraspAutoWindowsGrasping](./images/TurtleBot3GraspAutoWindowsGrasping.png)

---
**Reference Video**  
(Image recognition is slow because no GPU is used.)  
[![Movie](https://img.youtube.com/vi/eZgu1bO7KMM/0.jpg)](https://www.youtube.com/watch?v=eZgu1bO7KMM)
