# Overview
This example records and plays back the motions of a human, a robot, and several objects.  
A record/playback function for motions and messages has been added to [[(HSR)Cleanup Task using Cloud and VR|HSR_CleanupTaskUsingCloudAndVR]].  
Please try [[(HSR)Cleanup Task using Cloud and VR|HSR_CleanupTaskUsingCloudAndVR]] first.  

A record/playback button has been added to the upper right of the screen.   
Motions and messages are recorded in a text file.

![CleanupRec_Overview](./Tutorials/images/CleanupRec_Overview.png)


# Prerequisites
Please refer [[the prerequisites of (HSR)Cleanup Task using Cloud and VR|HSR_CleanupTaskUsingCloudAndVR#prerequisites]].

# Environments
Please refer [[the environment construction of (HSR)Cleanup Task using Cloud and VR|HSR_CleanupTaskUsingCloudAndVR#environment-construction]].


# Execution Procedure
## Recording Procedure

1. Launch the human (VR) side and robot (ROS) side according to [[the execution procedure of (HSR)Cleanup Task using Cloud and VR|HSR_CleanupTaskUsingCloudAndVR#execution-procedure]].
    - Human (VR) side execution procedure  
Start the [Assets/SIGVerse/ExampleScenes/HSR/HsrCleanupVRwithMotionRecorder(.unity)] scene
    - Robot (ROS) side execution procedure
      ```sh
      roslaunch sigverse_hsr_teleop_key teleop_key.launch
      ```
1. Press the start recording button to start recording.  
![CleanupRec_RecStart](./Tutorials/images/CleanupRec_RecStart.png)
1. Operate a human avatar and robot avatar.
1. Press the stop recording button.  
![CleanupRec_RecStop](./Tutorials/images/CleanupRec_RecStop.png)
1. Under the MotionData folder, you can check the data file in Motions_yyyyMMdd_HHmmss.dat format.  
![CleanupRec_DataFolder](./Tutorials/images/CleanupRec_DataFolder.png)
1. Stop the application.   
    **You can continue to enter the playback mode without exiting, but basically you need to reboot.**

**Reference Video**  
[![Movie](https://img.youtube.com/vi/8g09wngT2_g/0.jpg)](https://www.youtube.com/watch?v=8g09wngT2_g)


## Playback Procedure

1. Press the play mode start button on the login screen of the application.  
![CleanupRec_PlaybackStart](./Tutorials/images/CleanupRec_PlaybackStart.png)
1. Click YES on the confirmation panel.  
![CleanupRec_PlaybackYes](./Tutorials/images/CleanupRec_PlaybackYes.png)
1. Press the Read File button on the playback panel and then select the recorded data file.  
![CleanupRec_PlayReadFile](./Tutorials/images/CleanupRec_PlayReadFile.png)
1. Press the start playback button to play the recorded motions.  
![CleanupRec_PlayStart](./Tutorials/images/CleanupRec_PlayStart.png)
1. Press the stop playback button to stop the playing.  
![CleanupRec_PlayStop](./Tutorials/images/CleanupRec_PlayStop.png)

**Reference Video**  
[![Movie](https://img.youtube.com/vi/NMkl8-jXq-o/0.jpg)](https://www.youtube.com/watch?v=NMkl8-jXq-o)

# Note
## Object list related to recording
1. MotionRecorder(GameObject)
1. MessagePlayback(GameObject)
1. Add items to the Extra Message Destinations of ChatManager(script) of ChatManager(GameObject)
