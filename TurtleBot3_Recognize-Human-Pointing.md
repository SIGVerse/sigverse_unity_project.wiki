# Recognizing Human Pointing Direction with TurtleBot3

In this example, TurtleBot3 recognizes the pointing direction of the human avatar and rotates the Manipulator in that direction.

Human detection is performed using [yolo_ros](https://github.com/mgonzs13/yolo_ros)(YOLO).  

## Prerequisite
Please refer [[here|Build-All-Packages]] to install and build required packages.  

## Startup Procedure

Start the Ubuntu side and then the Windows side.

### Ubuntu Side Startup Procedure

Open a new terminal and run the following command:
```sh
ros2 launch sigverse_turtlebot3 recognize_pointed_direction_launch.xml
```

### Windows Side Startup Procedure

Start the [Assets/SIGVerse/ExampleScenes/Turtlebot3/Pointing(.unity)] scene with reference to [[this page|Tutorial-using-ROS#unity-scene-execution]].


## Run

When you press the left and right arrow keys after focusing on the Unity window, the right hand of the human character moves.   
Then press the Space key and TurtleBot3 will rotate the Manipulator in the direction that the human character points.

If you want to finish, stop the Unity side and then the ROS side.

Ubuntu side &emsp;(It might differ from the latest version) 
![TurtleBot3PointingUbuntu](./images/TurtleBot3PointingUbuntu.png)

Windows side &emsp;(It might differ from the latest version) 
![TurtleBot3PointingWindows](./images/TurtleBot3PointingWindows.png)

---
**Reference Video** &emsp;(It might differ from the latest version)  
[![Movie](https://img.youtube.com/vi/riYd6QC-WXI/0.jpg)](https://www.youtube.com/watch?v=riYd6QC-WXI)
