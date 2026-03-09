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

The example given in the [plugins tutorial](https://github.com/homuler/MediaPipeUnityPlugin/blob/3f57084886b594392ef145133e92d1b539548919/docs/Tutorial-Task-API.md#get-landmark-coordinates) is for face tracking. With some tweaking,  it can work for pose tracking too.

We'll start with just getting the project setup with the plugin, and importing the sample projects. We'll run the sample code for pose tracking, which draws a skeleton over the detected keypoints. That should give you a good idea as to what is happening overall.

Then we'll setup a scene to attach game objects to any of the tracked body parts.

## Method

### Part 1 - Project Setup

1. Go to the releases page of the [MediaPipeUnityPlugin Github at this link](https://github.com/homuler/MediaPipeUnityPlugin/releases).
    - Download the latest version of **MediaPipeUntiyPlugin-all.zip** and **com.github.homuler.mediapipe-0.16.3.tgz**.
    - <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Screenshot%202026-01-28%20at%2010.52.25.png" width="70%">
2. Create a new Unity project for Lab 6. Unlike last time, don't import any of the AR packages.
3. Go to Player Settings:
    - Change player settings like in steps 6 and 7, then 12 - 15 of the [lab 1 instructions].
    - Reminder we are not intslalling AR foundation for this lab
4. From the top bar go to Window > Package Management > Package Manager, click the **+** button in the top left corner, and select _"Install package from tarball"_
    - Select **com.github.homuler.mediapipe-0.16.3.tgz** from wherever you saved it.
	- If it pops up a warning about a missing signature, just click close.
5. When it has imported, in the package manager window go to the "In project" tap on the left, find MediaPipe Unity Plugin. Click on it.
6. From "Samples", import both "**Official Solutions**" and "**Tutorial**"

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Screenshot%202026-01-28%20at%2011.13.41.png" width="70%">

5. Unzip **MediaPipeUntiyPlugin-all.zip**. Inside the extracted folder, look for **Assets > StreamingAssets**.
    - Copy this entire folder into your Unity Projects Assets folder
    - <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310093305.png" width="70%">
    - The StreamingAssets folder is very important. It is where you store text files that you want included in a build for a mobile app.
6. In Unity, go to **Assets > Samples > MediaPipe Unity  Plugin> 0.16.3 > Official Solutions > Scenes**.
    - You'll see something called **AppSettings**. Click this and look at the inspector
    - <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310093619.png" width="70%">
7. Change the following settings
    - Default Image Source => **Web Camera**
    - Preferable Inference Mode => **GPU**
    - Asset Loader Type => **Streaming Assets**
8. Go to **Assets > Samples > MediaPipe Unity  Plugin> 0.16.3 > Official Solutions > Scenes > Pose Landmark Detection**
    - Open the Pose Landmark Detection scene
    - <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310094559.png" width="70%">
9. Open Build Settings
    - Switch the platform to iOS or Android
    - Add the open scene (making sure it's at the top of the scene list)
    - Check the box next to development build
    - Build and run to your device

You should see something like this:

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310095014.png" width="70%">

If you don't, try this:

- Click the camera button at the bottom (it's very small)
- <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310095227.png" width="70%">
- Change the **Source** option to your User facing camera
- If you can't press the button, try resizing it in unity or pointing your camera at your neighbour. 

## Part 2 - Doing Something with the output

In this part, we will be actually attaching digital objects to the different body parts.

If you go to [this link](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker), you'll find the documentation for pose estimation on Mediapipe. At the bottom is this image:

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/pose_landmarks_index.png" width="70%">

Each landmark on the human body has a designated number. Some applications (like 3d avatars) match the detected landmarks to a 3d character rig. Another interesting project I think.

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/00.jpg" width="70%">

<img src="https://pages.adobe.com/character/en/media_1085942081f39b11972251dc2ec8b47fc4d21cf6e.png?width=2000&format=webply&optimize=medium" width="70%">

## Method

1. Still in the same project as last time, go to **Assets > Samples > MediaPipe Unity  Plugin> 0.16.3 > Tutorial > Tasks**.
    - Open the face landmark detection scene
    - <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310102155.png" width="70%">
2. In the **Hierarchy** window, there is an object called **FaceLandmarkerRunner**. Click on it
3. In the inspector, click the checkmark next to its name at the top to disable it
	- Should look greyed out in the hierarchy  
    - <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310102328.png" width="70%">
4. **Right Click** in the **Hierarchy** window, then click **Create Empty**.
    - name it "**BodyPoseRunner**"
5. In the same folder as the scene, create a new C# MonoBehaviour Script.
    - Call it "**BodyLandmarksRunner**"
6. Copy and paste in the following script

```C#
using System.Collections;
using UnityEngine;
using UnityEngine.UI;
using Mediapipe.Unity.CoordinateSystem;

using Stopwatch = System.Diagnostics.Stopwatch;
using Mediapipe.Tasks.Vision.PoseLandmarker;

namespace Mediapipe.Unity.Tutorial
{
    public class BodyLandmarksRunner : MonoBehaviour
    {
        private const int FRONT_FACING_CAMERA_INDEX = 1;
        private const int LEFT_WRIST_INDEX = 15;
        private const int RIGHT_WRIST_INDEX = 16;

        [SerializeField] private RawImage screen;
        [SerializeField] private int width = 1080;
        [SerializeField] private int height = 1920;
        [SerializeField] private int fps = 30;

        [SerializeField] private GameObject sword;
        [SerializeField] private GameObject shield;

        // Assign Packages/com.github.homuler.mediapipe/PackageResources/MediaPipe/pose_landmarker_lite.bytes to this in the inspector
        [SerializeField] private TextAsset modelAsset;

        private WebCamDevice webCamDevice;

        private WebCamTexture webCamTexture;

        private IEnumerator Start()
        {
            yield return InitializeCamera();
            ConfigureScreen();

            SetupWeapons();

            var options = new PoseLandmarkerOptions(
                baseOptions: new Tasks.Core.BaseOptions(
                    Tasks.Core.BaseOptions.Delegate.CPU,
                    modelAssetBuffer: modelAsset.bytes
                ),
                runningMode: Tasks.Vision.Core.RunningMode.VIDEO
            );

            using var poseLandmarker = PoseLandmarker.CreateFromOptions(options);

            yield return PoseDetectionLoop(poseLandmarker);
        }

        private IEnumerator InitializeCamera()
        {
            //Grap the devices camera
            if (WebCamTexture.devices.Length == 0)
            {
                throw new System.Exception("Web Camera devices are not found");
            }

            webCamDevice = WebCamTexture.devices[FRONT_FACING_CAMERA_INDEX];
            //Link webcam to the texture we will render on the screen
            webCamTexture = new WebCamTexture(webCamDevice.name, width, height, fps);
            webCamTexture.Play();

            // NOTE: On macOS, the contents of webCamTexture may not be readable immediately, so wait until it is readable
            yield return new WaitUntil(() => webCamTexture.width > 16);
        }

        private void ConfigureScreen()
        {
            screen.rectTransform.sizeDelta = new Vector2(width, height);
            screen.texture = webCamTexture;
            screen.rectTransform.localEulerAngles = new Vector3(0, 0, -webCamTexture.videoRotationAngle);
        }

        private void SetupWeapons()
        {
            sword.transform.localPosition = new Vector3(0, 0, 0);
            sword.transform.localEulerAngles = new Vector3(0, 0, -webCamTexture.videoRotationAngle);
            sword.transform.localScale = new Vector3(1000f, 1000f, 1000f);
            sword.SetActive(false);

            shield.transform.localPosition = new Vector3(0, 0, 0);
            shield.transform.localEulerAngles = new Vector3(0, 180, -webCamTexture.videoRotationAngle);
            shield.transform.localScale = new Vector3(1000f, 1000f, 1000f);
            shield.SetActive(false);
        }

        private void OnDestroy()
        {
            if (webCamTexture != null)
            {
                webCamTexture.Stop();
            }
        }

        private IEnumerator PoseDetectionLoop(PoseLandmarker poseLandmarker)
        {
            Debug.Log("Running Pose Loop");
            using var textureFrame = new Experimental.TextureFrame(webCamTexture.width, webCamTexture.height, TextureFormat.RGBA32);
            var screenRect = screen.rectTransform.rect;

            var stopwatch = new Stopwatch();
            stopwatch.Start();
            var waitForEndOfFrame = new WaitForEndOfFrame();

            while (true)
            {
                var imageProcessingOptions = new Tasks.Vision.Core.ImageProcessingOptions(rotationDegrees: 0);

                textureFrame.ReadTextureOnCPU(webCamTexture, flipHorizontally: false, flipVertically: true);
                using var image = textureFrame.BuildCPUImage();

                var result = poseLandmarker.DetectForVideo(image, stopwatch.ElapsedMilliseconds, imageProcessingOptions);

                if (result.poseLandmarks?.Count > 0)
                {
                    var landmarks = result.poseLandmarks[0].landmarks;

                    UpdateSwordPosition(landmarks[LEFT_WRIST_INDEX], screenRect);
                    UpdateShieldPosition(landmarks[RIGHT_WRIST_INDEX], screenRect);
                }
                else
                {
                    HideWeapons();
                }

                yield return waitForEndOfFrame;
            }
        }

        private void UpdateSwordPosition(Tasks.Components.Containers.NormalizedLandmark leftWrist, UnityEngine.Rect screenRect)
        {
            var position = screenRect.GetPoint(in leftWrist);
            position.z = 0; // Ignore Z estimate
            sword.transform.localPosition = position;
            sword.SetActive(true);
        }

        private void UpdateShieldPosition(Tasks.Components.Containers.NormalizedLandmark rightWrist, UnityEngine.Rect screenRect)
        {
            var position = screenRect.GetPoint(in rightWrist);
            position.z = 0;  // Ignore Z estimate
            shield.transform.localPosition = position;
            shield.SetActive(true);
        }

        private void HideWeapons()
        {
            sword.SetActive(false);
            shield.SetActive(false);
        }
    }
}
```


7. Back to the unity editor, add the script to **BodyLandmarksRunner** to the **BodyPoseRunner** object.
    
8. Click the **arrow** icon next to the **Canvas** object. Drag and drop the **Screen** object to the screen part of **BodyLandmarksRunner**.

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Screen%20Recording%202026-01-28%20at%2011.53.17.gif" width="80%">

9. Set these values under BodyLandmarksRunner
    - Width => 1080
    - Hight => 1920
    - FPS => 30
10. Go to [this link to the Unity asset store](https://assetstore.unity.com/packages/3d/props/weapons/low-poly-rpg-fantasy-weapons-lite-226554) and download the low-poly weapons package.
    
11. From the top bar of Unity, Click **Window > Package Management > Package Manager**
    
12. Find **Low Poly Weapons Lite** in the **My Assets** tab
    
    - Download, import them into your project
    - <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310103551.png" width="70%">
    - <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310103600.png" width="70%">
    - <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310103649.png" width="70%">
13. Go to **Assets > LowPolyWeaponsRPGLite > Prefabs**.
    
    - Drag the **Sword_01** and **Shield_01** prefabs into the hiearchy window and make them children of the Screen
    - <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310103836.png" width="70%">
14. Go back to the **BodyLandmarksRunner** component of the **BodyPoseRunner** object and drag the Sword and Shield objects form the hierarchy window into the available slots
    
    - <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab6_Images/Pasted%20image%2020250310103929.png" width="70%">
15. Finally, go to **Packages > MediaPipe Unity Plugin > PackageResources > MediaPipe**
    
    - Find **pose_landmarker_lite.bytes** (be careful to get the right file. There are several that start with "pose_landmark". Make sure that the file name ends with **"lite"**)
    - Drag this into the Model Asset part of **BodyLandmarksRunner**
16. Build and run the new scene (don't forget to switch it in the build settings)