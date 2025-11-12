# Execute Cleanup task with TIAGo
## Startup Procedure

Start the Ubuntu side and then the Windows side.

### Ubuntu side startup procedure

Open a new terminal and run the following command:
```sh
roslaunch sigverse_tiago_teleop_key teleop_key.launch
```

To start rviz, execute the following command.
```sh
roslaunch sigverse_tiago_teleop_key teleop_key_with_rviz.launch
```

### Windows startup procedure

Start the [Assets/SIGVerse/ExampleScenes/TIAGo/TIAGoCleanup(.unity)] scene with reference to [[here|ROS1_Tutorial-using-ROS#unity-scene-execution]].


## Run

You can control TIAGo by keyboard operation on the teleop_key.launch terminal.

This example is a task to grasp one of the objects on the desk and carry it somewhere.   
When "1" is entered on the ROS side, task message is sent from Unity to ROS.   
When "2" is entered on the ROS side, the human avatar will tell you what to grasp and where to carry it by pointing.

Please operate the robot to grasp and carry the target object.   
If the cleanup task is successful, "Task Finished" is displayed.  
    **Check the terminal for details of the operation.**

If you want to finish, stop the Unity side and then the ROS side.


Ubuntu side (The details may differ from the latest version)
![TIAGoCleanupUbuntu](ROS1/images/ROS1_TIAGoCleanupUbuntu.png)

Windows side (The details may differ from the latest version)
![TIAGoCleanupWindows](ROS1/images/ROS1_TIAGoCleanupWindows.png)

---
**Reference Video**  
[![Movie](https://img.youtube.com/vi/qdPrYuMoHS0/0.jpg)](https://www.youtube.com/watch?v=qdPrYuMoHS0)
