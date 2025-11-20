# ROS2 Build – All Packages

Please make sure that [[the Core Packages|Tutorial-using-ROS]] build successfully beforehand.

## YOLO_ROS Setup
CUDA must be installed on Ubuntu.  
It is also possible to use the CPU without installing CUDA, but the recognition speed will be significantly slower.

The procedure is as follows:
1. If you want to use CUDA, install the NVIDIA driver.
2. If you want to use CUDA, download and install it from [here](https://developer.nvidia.com/cuda-downloads).    
(For details, please adjust according to your PC and NVIDIA Driver environment.)
3. Install yolo_ros. Please follow the [official installation instructions](https://github.com/mgonzs13/yolo_ros) as the primary reference. For reference, the verified steps are shown below.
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
colcon build --symlink-install --packages-skip sigverse_turtlebot3
source ~/ros2_ws/install/setup.bash
```
4. If you want to use CUDA, modify config files.  
Please change the YOLO "device" parameter in the launch file from "cpu" to "cuda:0".
5. Download YOLO models
```sh
mkdir ~/yolo_weights
cd ~/yolo_weights
wget https://github.com/ultralytics/assets/releases/download/v8.3.0/yolo11n.pt
wget https://github.com/ultralytics/assets/releases/download/v8.3.0/yolo11n-pose.pt
```

## Clone the official TurtleBot3 packages
```sh
cd ~/ros2_ws/src
git clone --depth=1 --filter=blob:none --sparse -b humble https://github.com/ROBOTIS-GIT/turtlebot3_manipulation.git
cd turtlebot3_manipulation
git sparse-checkout set turtlebot3_manipulation_description
```

## Build – All Packages
```sh
cd ~/ros2_ws
colcon build --symlink-install
source ~/ros2_ws/install/setup.bash
```
