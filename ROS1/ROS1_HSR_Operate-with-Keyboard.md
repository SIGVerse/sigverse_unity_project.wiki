# Operate HSR with keyboard

## Startup Procedure

Start the Ubuntu side and then the Windows side.

### Ubuntu side startup procedure

Open a new terminal and run the following command:
```sh
roslaunch sigverse_hsr_teleop_key teleop_key.launch
```

To start rviz, execute the following command.
```sh
roslaunch sigverse_hsr_teleop_key teleop_key_with_rviz.launch
```

### Windows side startup procedure

Start the [Assets/SIGVerse/ExampleScenes/HSR/HsrTeleop(.unity)] scene with reference to [[here|ROS1_Tutorial-using-ROS#unity-scene-execution]].

  * A room will appear when you start. The room is randomly selected from 4 types.


## Run

You can control HSR by keyboard operation on the teleop_key.launch terminal.
  * Check the terminal for details of the operation.
  * Head's Stereo Camera is disabled to reduce communication load.

If you want to finish, stop the Unity side and then the ROS side.


Ubuntu side (teleop_key_with_rviz.launch) (The details may differ from the latest version)
![HSRTeleopKeyUbuntu](ROS1/images/ROS1_HSRTeleopKeyUbuntu.png)

Windows side (The details may differ from the latest version)
![HSRTeleopKeyWindows](ROS1/images/ROS1_HSRTeleopKeyWindows.png)


---
**Reference Video**  
[![Movie](https://img.youtube.com/vi/MMBuCuHP4zk/0.jpg)](https://www.youtube.com/watch?v=MMBuCuHP4zk)
