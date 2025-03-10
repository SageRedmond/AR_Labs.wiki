## Mediapipe pose docs link
https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker

## Forward
- Unlike iOS, android (ARCore) does not support body/pose tracking. 
- Developing an ARFoundation body tracking app is relatively easy on iOS (it's about as complex as face tracking). However, since the majority of the class use android, an alternate approach needed to be taken.
- Mediapipe is a google open-source project that comes with a suite of ML models for loads of different applications, such as:
	- Image classification and segmentation
	- Object detections
	- Hand tracking
	- Gesture recognition
	- Pose tracking
	- etc...
- Knowing how to integrate mediapipe into your projects will be a huge advantage.
- The most popular and well documents plugin for Unity for mediapipe is by [Homuler on github](https://github.com/homuler/MediaPipeUnityPlugin).

So, in this lab, we won't be using AR Foundation. 
- There is an [issue on the plugins GitHub](https://github.com/homuler/MediaPipeUnityPlugin/issues/1261) that talks about routing the AR camera input through the plugin. I'll leave that to you if you'd like to figure it out. Could make a good project. 

The example given in the [plugins tutorial](https://github.com/homuler/MediaPipeUnityPlugin/blob/3f57084886b594392ef145133e92d1b539548919/docs/Tutorial-Task-API.md#get-landmark-coordinates) is for face tracking. I managed to get it working for pose tracking instead.

We'll start with just getting the project setup with the plugin, and importing the sample projects. 
We'll run the sample code for pose tracking, which draws a skeleton over the detected keypoints. That should give you a good idea as to what is happening overall.

Then we'll setup a scene to attach game objects to any of the tracked body parts.

## Method
### Part 1 - Project Setup
1. Go to the releases page of the MediaPipeUnityPlugin Github at [this link](https://github.com/homuler/MediaPipeUnityPlugin/releases).
	- Download the latest version of **MediaPipeUntiyPlugin-all.zip** and **MediaPipeUnity.0.16.0.unitypackage**.
	- ![Pasted image 20250310090745](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310090745.png)
2. Create a new Unity project for Lab 6. Don't import any of the AR packages.
3. Go to Player Settings:
	- Change player settings like in the [lab 1 instructions].
4. From the top bar select **Assets > Import Package > Custom Package...**
	- Select **MediaPipeUnity.0.16.0.unitypackage** from where ever you saved it. 
5. Unzip **MediaPipeUntiyPlugin-all.zip**. Inside the extracted folder, look for **Assets > StreamingAssets**.
	- Copy this entire folder into your Unity Projects Assets folder
	- ![Pasted image 20250310093305](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310093305.png)
	- The StreamingAssets folder is a very important folder. It is where you store text files that you want included in a build for a mobile app.
6. In Unity, go to **Assets > MediaPipeUnity > Samples > Scenes**.
	- You'll see something called **AppSettings**. Click this and look at the inspector
	- ![Pasted image 20250310093619](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310093619.png)
7. Change the following settings
	- Default Image Source => **Web Camera**
	- Preferable Inference Mode => **GPU**
	- Asset Loader Type => **Streaming Assets**
8. Go to **Packages > MediaPipe Unity Plugin > Runtime > Plugins > Android**
	- Select the asset in this folder (looks like a puzzle piece)
	- In the inspector, check the box next to **Load on Startup**
9. Go to **Assets > MediaPipeUnity > Samples > Scenes > Pose Landmark Detection**
	- Open the Pose Landmark Detection scene
	- ![Pasted image 20250310094559](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310094559.png)
10. Open Build Settings
	- Switch to the android platform
	- Add the open scene
	- Check the box next to development build
	- Build and run to your device

You should see something like this:

![Pasted image 20250310095014](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310095014.png)

If you don't, try this:
- Click the camera button at the bottom (it's very small)
- ![Pasted image 20250310095227](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310095227.png)
- Change the Source option to your User facing camera