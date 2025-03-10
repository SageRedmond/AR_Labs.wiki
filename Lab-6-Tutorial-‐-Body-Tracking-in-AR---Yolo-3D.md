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


## Part 2 - Doing Something with the output
In this part, we will be actually attaching digital objects to the different body parts.

If you go to [this link](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker), you'll find the documentation for pose estimation on mediapipe.
At the bottom is this image:

![pose_landmarks_index](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/pose_landmarks_index.png)

Each landmark on the human body has a designated number. Some applications (like 3d avatars) match the detected landmarks to a 3d character rig. Another interesting project I think. 

![00](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/00.jpg)

## Method
1. Still in the same project as last time, go to **Assets > MediaPipeUnity > Tutorial > Tasks**.
	- Open the face landmark detection scene
	- ![Pasted image 20250310102155](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310102155.png)
2. In the **Hierarchy** window, there is an object called **FaceLandmarkerRunner**. Click on it
3. In the inspector, click the checkmark next to its name at the top to disable it
	- ![Pasted image 20250310102328](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310102328.png)
4. **Right Click** in the **Hierarchy** window, then click **Create Empty**.
	- name it "**BodyPoseRunner**"
5. In the same folder as the scene, create a new C# Script. 
	- Call it "**BodyLandmarksRunner**"
6. Copy and paste in the following script

```C#
using System.Collections;
using UnityEngine;
using UnityEngine.UI;
using Mediapipe.Unity.CoordinateSystem;
using Mediapipe.Tasks.Vision.FaceLandmarker;

using Stopwatch = System.Diagnostics.Stopwatch;
using NUnit.Framework.Constraints;
using Mediapipe.Tasks.Vision.PoseLandmarker;

namespace Mediapipe.Unity.Tutorial
{
    public class BodyLandmarksRunner : MonoBehaviour
    {
        [SerializeField] private RawImage screen;
        [SerializeField] private int width;
        [SerializeField] private int height;
        [SerializeField] private int fps;

        [SerializeField] private GameObject sword;
        [SerializeField] private GameObject shield;

        // Assign Packages/com.github.homuler.mediapipe/PackageResources/MediaPipe/pose_landmarker_lite.bytes to this 
        [SerializeField] private TextAsset modelAsset;
        private WebCamTexture webCamTexture;
        private Quaternion baseRotation;

        private IEnumerator Start()
        {
            //Grap the devices camera
            if (WebCamTexture.devices.Length == 0)
            {
                throw new System.Exception("Web Camera devices are not found");
            }
            // set to 1 for the user facing camera
            var webCamDevice = WebCamTexture.devices[1];
            //Link to the teture we will render to the screen
            webCamTexture = new WebCamTexture(webCamDevice.name, width, height, fps);
            
            webCamTexture.Play();

            // NOTE: On macOS, the contents of webCamTexture may not be readable immediately, so wait until it is readable
            yield return new WaitUntil(() => webCamTexture.width > 16);

            //Define the screen size
            screen.rectTransform.sizeDelta = new Vector2(width, height);
            //Set the output of the webcam as the screens texture i.e. render the camera to the screen
            screen.texture = webCamTexture;
            screen.rectTransform.localEulerAngles = new Vector3(0, 0, -webCamTexture.videoRotationAngle);

            // yield return GpuManager.Initialize();

            // using var gpuResources = GpuManager.IsInitialized ? GpuManager.GpuResources : null;

            // //creating the tasks (make sure to include using Mediapipe.Tasks.Vision.FaceLandmarker;)
            // var options = new PoseLandmarkerOptions(
            //     baseOptions: new Tasks.Core.BaseOptions(
            //         Tasks.Core.BaseOptions.Delegate.GPU,
            //         modelAssetBuffer: modelAsset.bytes
            //     ),
            //     runningMode: Tasks.Vision.Core.RunningMode.VIDEO
            // // runningMode: Tasks.Vision.Core.RunningMode.LIVE_STREAM,
            // // resultCallback: (PoseLandmarkerResult result, Image image, long timestamp) =>
            // // {
            // //     // NOTE: This is called from a thread other than the main thread
            // //     Debug.Log(result);
            // // }
            // );

            // using var poseLandmarker = PoseLandmarker.CreateFromOptions(options, gpuResources);

            //creating the tasks (make sure to include using Mediapipe.Tasks.Vision.FaceLandmarker;)
            var options = new PoseLandmarkerOptions(
                baseOptions: new Tasks.Core.BaseOptions(
                    Tasks.Core.BaseOptions.Delegate.CPU,
                    modelAssetBuffer: modelAsset.bytes
                ),
                runningMode: Tasks.Vision.Core.RunningMode.VIDEO
            // runningMode: Tasks.Vision.Core.RunningMode.LIVE_STREAM,
            // resultCallback: (PoseLandmarkerResult result, Image image, long timestamp) =>
            // {
            //     // NOTE: This is called from a thread other than the main thread
            //     Debug.Log(result);
            // }
            );

            using var poseLandmarker = PoseLandmarker.CreateFromOptions(options);

            var stopwatch = new Stopwatch();
            stopwatch.Start();
            var waitForEndOfFrame = new WaitForEndOfFrame();
            // var tmpTexture = new Texture2D(webCamTexture.width, webCamTexture.height, TextureFormat.RGBA32, false);

            using var textureFrame = new Experimental.TextureFrame(webCamTexture.width, webCamTexture.height, TextureFormat.RGBA32);
            var screenRect = screen.rectTransform.rect;

            sword.transform.localPosition = new Vector3(0, 0, 0);
            sword.transform.localEulerAngles = new Vector3(0, 0, -webCamTexture.videoRotationAngle);
            sword.transform.localScale = new Vector3(1000f, 1000f, 1000f);
            sword.SetActive(false);

            shield.transform.localPosition = new Vector3(0, 0, 0);
            shield.transform.localEulerAngles = new Vector3(0, 180, -webCamTexture.videoRotationAngle);
            shield.transform.localScale = new Vector3(1000f, 1000f, 1000f);
            shield.SetActive(false);

            while (true)
            {
                var imageTransformationOptions = Experimental.ImageTransformationOptions.Build(
                    shouldFlipHorizontally: webCamDevice.isFrontFacing,
                    isVerticallyFlipped: webCamTexture.videoVerticallyMirrored,
                    rotation: (RotationAngle)webCamTexture.videoRotationAngle
                );
                var flipHorizontally = imageTransformationOptions.flipHorizontally;
                var flipVertically = imageTransformationOptions.flipVertically;
                var imageProcessingOptions = new Tasks.Vision.Core.ImageProcessingOptions(rotationDegrees: 0);

                textureFrame.ReadTextureOnCPU(webCamTexture, flipHorizontally: false, flipVertically: true);
                using var image = textureFrame.BuildCPUImage();

                var result = poseLandmarker.DetectForVideo(image, stopwatch.ElapsedMilliseconds, imageProcessingOptions);

                if (result.poseLandmarks?.Count > 0)
                {
                    var landmarks = result.poseLandmarks[0].landmarks;
                    var leftHand = landmarks[15];
                    var rightHand = landmarks[16];

                    var leftPosition = screenRect.GetPoint(in leftHand);
                    // leftPosition.z = 0; // ignore Z
                    leftPosition.z = leftHand.z; // ignore Z
                    sword.transform.localPosition = leftPosition;
                    sword.SetActive(true);

                    var rightPosition = screenRect.GetPoint(in rightHand);
                    rightPosition.z = 0; // ignore Z
                    shield.transform.localPosition = rightPosition;
                    shield.SetActive(true);
                }
                else
                {
                    sword.SetActive(false);
                    shield.SetActive(false);
                }

                yield return waitForEndOfFrame;
            }
        }
        private void OnDestroy()
        {
            if (webCamTexture != null)
            {
                webCamTexture.Stop();
            }
        }
    }
}
```

- This script cotnains some commented code for getting the image processing to work on the GPU rather than the CPU. We'll use the CPU for now.

7. Back to the unity editor,  add the script to **BodyLandmarksRunner** to the **BodyPoseRunner** object.
8. Click the **arrow** icon next to the **Canvas** object. Drag and drop the **Screen** object to the screen part of **BodyLandmarksRunner**.
9. Set these values
	- Width => 1080
	- Hight => 1920
	- FPS => 30
10. Go to [this link to the Unity asset store](https://assetstore.unity.com/packages/3d/props/weapons/low-poly-rpg-fantasy-weapons-lite-226554) and download the low-poly weapons package.
11. From the top bar of Unity,  Click **Window > Package Manger**
12. Find **Low Poly Weapons Lite** in the **My Assets** tab
	- Download, import them into your project
	- ![Pasted image 20250310103551](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310103551.png)
	- ![Pasted image 20250310103600](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310103600.png)
	- ![Pasted image 20250310103649](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310103649.png)
13. Go to **Assets > LowPolyWeaponsRPGLite > Prefabs**.
	- Drag the **Sword_01** and **Shield_01** prefabs into the hiearchy window and make them children of the Screen
	- ![Pasted image 20250310103836](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310103836.png)
14. Go back to the **BodyLandmarksRunner** component of the **BodyPoseRunner** object and drag the Sword and Shield objects form the hierarchy window into the available slots
	- ![Pasted image 20250310103929](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310103929.png)
15. Finally, go to **Packages > MediaPipe Unity Plugin > PackageResources > MediaPipe**
	- Find **pose_landmarker_lite.bytes**
	- Drag this into the Model Asset part of **BodyLandmarksRunner**

16. Build and run the new scene (don't forget to switch it in the build settings)