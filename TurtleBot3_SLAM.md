# Execute SLAM (Gmapping) with TurtleBot3

This example performs SLAM using a Laser Distance Sensor.

For the specifications of Laser Distance Sensor, please refer [here](http://emanual.robotis.com/docs/en/platform/turtlebot3/appendix_lds_01/#appendix-lds01).   
See [here](http://wiki.ros.org/gmapping) for an explanation of Gmapping.


## Startup Procedure

Start the Ubuntu side and then the Windows side.

### Ubuntu side startup procedure

Open a new terminal and run the following command:
```sh
ros2 launch sigverse_turtlebot3 slam_launch.xml
```

### Windows side startup procedure

Start the [Assets/SIGVerse/ExampleScenes/Turtlebot3/LaserDistanceSensor(.unity)] scene with reference to [[this page|Tutorial-using-ROS#unity-scene-execution]].


## Run

You can control TurtleBot3 by keyboard operation on the teleop_key terminal.

If you move TurtleBot3, you can see that the map is creating on RViz.
  * Check the terminal for details of the operation.
  * Because of the high image processing load, the robot's camera image transmission interval is set to 1000 [ms].    
(If you want to shorten the sending interval, please reduce the Sending Interval of the ZEDMiniPubCameraImageController attached to turtlebot3_with_open_manipulator/RosBridgeScripts)

If you want to finish, stop the Unity side and then the ROS side.


Ubuntu side &emsp;(It might differ from the latest version) 
![TurtleBot3SlamUbuntu](./images/TurtleBot3SlamUbuntu.png)

Windows side &emsp;(It might differ from the latest version) 
![TurtleBot3SlamWindows](./images/TurtleBot3SlamWindows.png)


---
**Reference Video** &emsp;(It might differ from the latest version)  
[![Movie](https://img.youtube.com/vi/RmfAUb1ytM4/0.jpg)](https://www.youtube.com/watch?v=RmfAUb1ytM4)
