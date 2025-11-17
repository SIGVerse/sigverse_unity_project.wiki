# Operate HSR with keyboard

## Startup Procedure

Start the Ubuntu side and then the Windows side.

### Ubuntu side startup procedure

Open a new terminal and run the following command:
```sh
ros2 launch sigverse_hsr_teleop_key teleop_key_launch.xml
```

To start rviz, execute the following command.
```sh
ros2 launch sigverse_hsr_teleop_key teleop_key_rviz_launch.xml
```

### Windows side startup procedure

Start the [Assets/SIGVerse/ExampleScenes/HSR/HsrTeleop(.unity)] scene with reference to [[this page|Tutorial-using-ROS#unity-scene-execution]].

  * A room will appear when you start. The room is randomly selected from 4 types.


## Run

You can control HSR by keyboard operation on the teleop_key.launch terminal.
  * Check the terminal for details of the operation.
  * Head's Stereo Camera is disabled to reduce communication load.

If you want to finish, stop the Unity side and then the ROS side.


Ubuntu side (teleop_key_rviz.launch) &emsp;(It might differ from the latest version) 
![HSRTeleopKeyUbuntu](./images/HSRTeleopKeyUbuntu.png)

Windows side &emsp;(It might differ from the latest version) 
![HSRTeleopKeyWindows](./images/HSRTeleopKeyWindows.png)


---
**Reference Video** &emsp;(It might differ from the latest version)  
[![Movie](https://img.youtube.com/vi/MMBuCuHP4zk/0.jpg)](https://www.youtube.com/watch?v=MMBuCuHP4zk)
