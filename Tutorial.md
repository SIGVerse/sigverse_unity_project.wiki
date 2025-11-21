
# System Requirements

The SIGVerse system requires Unity 3D on Windows. The developer team has confirmed the system feasibility based on Windows 11.

It is strongly recommended satisfying the [Unity 6.0 System Requirements](https://docs.unity3d.com/6000.0/Documentation/Manual/system-requirements.html).

**Unity Editor**  
![Unity Editor](./images/UnityEditor.png)

# Environment Setup
## Install Git for Windows

1. Open [Git for Windows page](https://gitforwindows.org/).
1. Click [Download] to download and install the app.


## Install Unity 3D

1. Open [Unity Hub download page](https://unity3d.com/get-unity/download).
1. Click [Download Unity Hub] to download and install the Unity Hub.
1. Launch Unity Hub, create an account, and sign in.
1. Open [Unity download page](https://unity3d.com/get-unity/download/archive).
1. Select [Unity 6] and [LTS].
1. Click [INSTALL] button for version 6000.0.62f1 and install Unity using Unity Hub.   
(There is no need to add modules on the add module window)


## Download SIGVerse Unity Project

1. Open [SIGVerse GitHub page](https://github.com/SIGVerse/unity_project).
1. Download the zip with [Code]->[Download ZIP] and unzip it.   
However, if the file path is too long, you may not be able to unzip or run the Unity scene.   
Please unzip it to a short directory such as "C:\SIGVerse".
1. Change the folder name from "sigverse_unity_project-master" to "sigverse_unity_project".

Note: Due to a known issue when using Quest 3, the OpenXR Plugin version is fixed to 1.15.1.  
Version 1.16.0 causes the problem. (See [the related issue](https://issuetracker.unity3d.com/issues/xr-interaction-toolkit-xr-controllers-are-inverted-by-y-axis-when-using-meta-quest-3-with-openxr-plugin))

## Open the Unity Project

1. Click [Projects]-[ADD] in Unity Hub.
1. Select the downloaded Unity project ([sigverse_unity_project]->[SIGVerseProject]) and click the [Select Folder] button.
1. Click [SIGVerseProject] in the project list.


# Tutorials
## Tutorials without ROS

Tutorials without ROS are [[here|Tutorial-without-ROS]].

## Tutorials using ROS

Tutorials using ROS are [[here|Tutorial-using-ROS]].
