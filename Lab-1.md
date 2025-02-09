[Basic Plane Detection YouTube Tutiorial](https://www.youtube.com/watch?v=mDLmqhhY-6g&t=154s)

[Placing Objects YouTube Tutorial](https://youtu.be/lYDfV-GaKQA?si=fv6GveTk6SV7WJTp)

**Objective**: By the end of this lab, students should be able to create a new 3D project in Unity and set it up to build an augmented reality application.

**End product**: An AR app that detects planes and places 3D object on them.

## Creating a new Project 
For more information, check out googles guide [here](https://developers.google.com/ar/develop/unity-arf/getting-started-ar-foundation#android_2)
1. Start up Unity Hub. Before making a new project, we need to first ensure the iOS/android module is installed.
	- Navigate to the **Installs** tab on the left.  
	- Check under the latest version of the editor for the word iOS/android. If you see it, skip to step 2. otherwise, continue reading.
	- Click the gear icon next to the editor version.![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Screenshot%202024-12-16%20at%2013.42.19.png)
	- Click "Add modules"
		- If you are building to an iOS device, check "**iOS Build Support**" (Approx. 800 MB)(Install Time Approx 1 minute)
		- If building to an android device, check "**Android Build Support**", including the SDK, NDK and OpenJDK (2.15GB) (Install Time Approx 7 minutes)
2. Go back to the projects tab and click "New Project"![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Screenshot%202024-12-16%20at%2013.57.08.png)
3. Select **"3D (Built-In Render Pipeline)"** as your template. Give it a name and deselect "Connect to Unity cloud" at the bottom. Then create the project.
4. When the editor has opened, go to File > Build settings
5. In the 'platform' section, select Android or iOS, then click "Switch Platform"![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Screenshot%202024-12-16%20at%2014.08.09.png)
	- For android devices I recommend checking the box next to "Development Build"
	- Otherwise, you will need to create a "key" for your android app
6. Open Window > Package manager
7. Switch from "Packages: In Project" to "Packages: Unity Registry".
8. Type "AR" into the search bar
	- **Important**: **Avoid the AR Bundle**. It includes a package for supporting the Magic leap, which overrides and breaks some of the other AR packages and scripts. 
	- If you are using Android, select the "**Google ARCore**" package
	- If you are using iOS, select the "**ARKit**" package.
	- Both these packages will install "**ARFoundation**" as a dependency, the main library Unity uses to create cross platform AR apps.
9. Restart the editor. 
	- If you see this warning, select "Yes"

	 ![300](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Screenshot%202024-12-16%20at%2014.21.02.png)
1. Go to Edit > Project Settings
2. Select 'Player' from the menu on the left
3. At the top but in a company name and a product name. 
4. Select Other Settings
	- For iOS
		- Scroll down to "Minimum iOS Version". make sure it is "11.0" or greater.
		- Check the box next to "Requires ARKit Support"
	- For Android
		- Scroll down to Identification > Minimum API Level. Set it to "API level 24"
		- Scroll up to 'Rendering' and un-check "Auto Graphics API
		- Remove "Vulkan" from the list of graphics APIs by selecting it and clicking the minus button in the bottom right corner
		- Scroll down to Configuration > Scripting backend. Make sure it is IL2CPP
		- Scroll down to Configuration > target architectures, then ensure both ARMv7 and ARM64 are enabled
5. Still in the Project Settings window, select "XR Plug-in Management" from the menu on the left
	- For iOS
		- Select the iOS tab and check "Apple ARKit" under Plug-in providers
	- For Android
		- Select the Android tab and check "Google ARCore" under Plug-in providers
6. Close the Project Settings window.

### Unity Editor Layout
Below is an image of the layout of the unity editor. I'll be using the terms shown throughout the lab instructions

![The unity inspectro, showing the names of various windows](https://unity-connect-prd.storage.googleapis.com/20220606/learn/images/7fabb375-5282-4852-9ecf-d8acc254052b_EditorExplore.png)

## Setting the scene
1. In the Hierarchy window on the left of the editor, delete the main camera object.
2. Right click and add an **ARSession** and an **XR origin** to the scene hierarchy ![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Screenshot%202024-12-16%20at%2014.49.43.png)
3. Right click again and add a 3D Object > Cube to the scene 
4. Click the cube, then click on the blue arrow and drag it out a little bit
5. While the cube is still selected, go to the Inspector on the right of the editor. Under 'Transform' set the x, y and z scale of the cube to be 0.3. Your scene should look like this
![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Screenshot%202024-12-16%20at%2015.00.52%2011.35.49.png)
6. Save the scene, then go to File > Build Settings
7. Click "Add Open Scene" 
8. Plug in your smartphone and click "Build and Run"
	- In the window that opens, create a new folder called "Build", then choose it as the target folder
	- Whenever you rebuild to iOS, you'll have the option to either "Append" or "Replace" the folders contents. Choose append if you want the build to go quickly. Choose replace if you want to cleanly rebuild the project from scratch
### (iOS only) The xcode project
The first time you build a project to iOS, the xcode build will inevitably fail. 
1. Select the red x in the top right corner of the xcode editor. Then click the issue from the panel on the left. (Should say "Unity-iPhone" requires a provisioning profile. Select a provisioning profile in the Signing & Capabilities editor.")
2. Check "Automatically manage signing"![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Screenshot%202024-12-18%20at%2013.49.06.png)
3. Select yourself as the team
4. Press the play button or cmd+R to rebuild and run. Then wait

## Plane Detection
1. Delete the cube from the hierarchy.
2. In the project window right-click assets and create a folder called "Prefabs".
3. In the hierarchy, right click, go to XR and create an "AR Default Plane"
4. Click the AR default plane object in the hierarchy, then drag it into the prefab folder
5. Click the XR Origin object in the hierarchy, then click "Add component" in the inspector window in the right.
	- Search for "AR Plan Manager"
6. Drag and drop the AR default plane prefab from the prefabs folder to the the "Plane Prefab" slot in the AR Plane Manager.![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Screenshot%202024-12-18%20at%2010.31.04.png)
	- If you build and run that app now, the app will overlay planes it detects with the prefab.

## Placing an object
1. Click the XR Origin object again in the hierarchy, then click "Add component" in the inspector window in the right.
	- Search for "AR Raycast Manager"
2. Create a folder called "Scripts" in the project window. 
3. Right click in the Scripts folder and create a new C# script called "PlaceObject"
4. Open PlaceObject.cs and paste this script in:
```C#
using System.Collections;
using System.Collections.Generic;
using Unity.VisualScripting;
using UnityEngine;
using UnityEngine.XR.ARFoundation;
using UnityEngine.XR.ARSubsystems;
using EnhancedTouch = UnityEngine.InputSystem.EnhancedTouch;

[RequireComponent(typeof(ARRaycastManager), typeof(ARPlaneManager))]
public class PlaceObject : MonoBehaviour
{
    [SerializeField] private GameObject objectPrefab;

    private ARRaycastManager aRRaycastManager;
    private ARPlaneManager aRPlaneManager;

    private List<ARRaycastHit> hits = new List<ARRaycastHit>();

    private void Awake(){
        aRRaycastManager = GetComponent<ARRaycastManager>();
        aRPlaneManager = GetComponent<ARPlaneManager>();
    }

    private void OnEnable(){
        EnhancedTouch.EnhancedTouchSupport.Enable();
        //Subscribe to onFingerDown Event
        EnhancedTouch.Touch.onFingerDown += FingerDown;
    }

    private void OnDisable() {
        EnhancedTouch.EnhancedTouchSupport.Disable();
        EnhancedTouch.Touch.onFingerDown -= FingerDown;
    }

    private void FingerDown(EnhancedTouch.Finger finger){
	    //Don't do anything if there are multiple fingers on the screen
        if(finger.index != 0) return;

        if (aRRaycastManager.Raycast(finger.currentTouch.screenPosition, hits, TrackableType.PlaneWithinPolygon)){
            foreach(ARRaycastHit hit in hits){
                Pose pose = hit.pose;
                GameObject obj = Instantiate(original: objectPrefab, position: pose.position, rotation: pose.rotation);
            }
        }
    }
}

```

5. Back to the editor, click the XR Origin object again in the hierarchy, then click "Add component" in the inspector window in the right.
	- Search for "PlaceObject"
6. Just like we did with the AR Default Plane object, create a new prefab to use with the code. 
	- I created a Cube object
	- For fun I then added this script to it
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class ObjectSpin : MonoBehaviour
{
    private Vector3 rotate = new Vector3(0, 1, 1);

    // Update is called once per frame
    void Update()
    {
        transform.eulerAngles += rotate;
    }
}
```

- Once you've created the prefab, delete the original from the Hierarchy window

7. Add your new prefab to the Place Object script in the XR origin's inspector![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Screenshot%202024-12-18%20at%2012.16.45.png)
8. Save your scene and build the project
9. Touch on a plane to place the cube

## Extra - plane filtering and rotating objects to face the camera
1. Create a new AR object prefab 
	- I made another Cube and called it "ArPlanePrefab"
2. Open the PlaceObject script again
3. Replace the line `[SerializeField] private GameObject objectPrefab;` with:

```C#
[SerializeField] private GameObject PlaneObjectPrefab;
[SerializeField] private GameObject WallAndRoofObjectPrefab;
```
4. Modify the FingerDown() function with the following code:
```C#
private void FingerDown(EnhancedTouch.Finger finger){
        //Don't do anything if there are multiple fingers on the screen
        if(finger.index != 0) return;

        if (aRRaycastManager.Raycast(finger.currentTouch.screenPosition, hits, TrackableType.PlaneWithinPolygon)){
            foreach(ARRaycastHit hit in hits){
                Pose pose = hit.pose;

                if (aRPlaneManager.GetPlane(trackableId: hit.trackableId).alignment == PlaneAlignment.HorizontalUp){
                    GameObject obj = Instantiate(original: PlaneObjectPrefab, position: pose.position, rotation: pose.rotation);

                    Vector3 objectPosition = obj.transform.position;
                    Vector3 cameraPosition = Camera.main.transform.position;
                    Vector3 direction = cameraPosition - objectPosition;
                    Vector3 targetRotationEuler = Quaternion.LookRotation(forward: direction).eulerAngles;
                    Vector3 scaledEular = Vector3.Scale(targetRotationEuler, obj.transform.up.normalized); // (0, 1, 0)
                    Quaternion targetRotation = Quaternion.Euler(scaledEular);
                    obj.transform.rotation = obj.transform.rotation * targetRotation;
                }
                else{
                    GameObject obj = Instantiate(original: WallAndRoofObjectPrefab, position: pose.position, rotation: pose.rotation);
                }
            }
        }
    }
```
5. Click on XR origin. In the inspector window, do the following under the Place Object Script
	-  Drag your previous prefab (the one with the spin script), to 'Wall and Roof Object Prefab' slot
	- Drag your newly made ArPlanePrefab into the 'Plane Object Prefab' slot![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Screenshot%202024-12-18%20at%2013.32.50.png)
6. Build and Run the app