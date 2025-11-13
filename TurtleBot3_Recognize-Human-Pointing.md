# TurtleBot3 recognizes human pointing direction

In this example, TurtleBot3 recognizes the pointing direction of the human avatar and rotates the Manipulator in that direction.

## Prerequisites

If you have already completed the following steps, this section can be skipped.

### Install yolo_ros
Please follow the [official installation instructions](https://github.com/mgonzs13/yolo_ros) as the primary reference.  
For reference, the verified steps are shown below.

```sh
cd ~/ros2_ws/src
git clone https://github.com/mgonzs13/yolo_ros.git
sudo apt install python3-pip
pip3 install -r yolo_ros/requirements.txt
cd ~/ros2_ws
sudo rosdep init
sudo rosdep update
rosdep update
rosdep install --from-paths src/yolo_ros --ignore-src -r -y
colcon build --symlink-install
source ~/ros2_ws/install/setup.bash
```

### Download YOLO11 models
Please refer to the following URL for details about YOLO11.  
- https://docs.ultralytics.com/models/yolo11/
- https://docs.ultralytics.com/tasks/pose/

```sh
mkdir ~/yolo_weights
cd ~/yolo_weights
wget https://github.com/ultralytics/assets/releases/download/v8.3.0/yolo11n.pt
wget https://github.com/ultralytics/assets/releases/download/v8.3.0/yolo11n-pose.pt
```

## Startup Procedure

Start the Ubuntu side and then the Windows side.

### Ubuntu side startup procedure

Open a new terminal and run the following command:
```sh
ros2 launch sigverse_turtlebot3 recognize_pointed_direction_launch.xml
```

### Windows side startup procedure

Start the [Assets/SIGVerse/ExampleScenes/Turtlebot3/Pointing(.unity)] scene with reference to [[here|Tutorial-using-ROS#unity-scene-execution]].


## Run

When you press the left and right arrow keys after focusing on the Unity window, the right hand of the human character moves.   
Then press the Space key and TurtleBot3 will rotate the Manipulator in the direction that the human character points.

If you want to finish, stop the Unity side and then the ROS side.

Ubuntu side (The details may differ from the latest version)
![TurtleBot3PointingUbuntu](./images/TurtleBot3PointingUbuntu.png)

Windows side (The details may differ from the latest version)
![TurtleBot3PointingWindows](./images/TurtleBot3PointingWindows.png)

---
**Reference Video**  
[![Movie](https://img.youtube.com/vi/Fkb2CMNixvI/0.jpg)](https://www.youtube.com/watch?v=Fkb2CMNixvI)
