
[Basic Plane Detection YouTube Tutiorial](https://www.youtube.com/watch?v=mDLmqhhY-6g&t=154s)

[Placing Objects YouTube Tutorial](https://youtu.be/lYDfV-GaKQA?si=fv6GveTk6SV7WJTp)

**Objective**: By the end of this lab, you will be able to create a new 3D project in Unity and set it up to build an augmented reality application.

**End products**: 
- A project folder you'll use for future labs
- An AR app that detects planes and places 3D object on them.

Make sure you have read [Device Requirements and Setup](https://github.com/SageRedmond/AR_Labs/wiki/Device-Requirements-and-Setup-(read-this-first)) before reading this sheet.
## Creating a new project 
For more detailed information, check out googles guide [here](https://developers.google.com/ar/develop/unity-arf/getting-started-ar-foundation#android_2)
1. Start up Unity Hub. Before making a new project, we need to first ensure the iOS/android module is installed.
	- Navigate to the **Installs** tab on the left.  
	- Check under the latest version of the editor for the word iOS/android. If you see it, skip to step 2. otherwise, continue reading.
	- Click the gear icon next to the editor version.
	  
	  <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab1_Images/Screenshot%202026-01-22%20at%2014.18.26.png" width="70%">
	- Click "Add modules"
		- If you are building to an iOS device, check "**iOS Build Support**" (Approx. 800 MB)(Install Time Approx 1 minute)
		- If building to an android device, check "**Android Build Support**", including the SDK, NDK and OpenJDK (2.15GB) (Install Time Approx 7 minutes)
2. Go back to the projects tab and click "New Project"
    <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab1_Images/Screenshot%202024-12-16%20at%2013.57.08.png" width="70%">
3. Select **"Universal 3D"** as your template. 
4. Click the down arrow next to the Project name. Ensure you have "Create new local project" is selected
5. Name the project whatever you want.
6. When the editor has opened, go to File > Build Profiles. A new window will open.
7. In the 'Platforms' section on the left, select "Android" or "iOS", then click the "Switch Platform" button.
	<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab1_Images/Screenshot%202026-01-21%20at%2011.54.02.png" width="50%">
	- For android devices I recommend checking the box next to "Development Build"
	- Otherwise, you will need to create a "key" for your android app
8. Open Window > Package management > Package manager. Another window will open.
9. On the left side, switch from "In Project" to "Unity Registry".
10. Type "AR" into the search bar
	- **Important: Avoid the AR Bundle**. It includes a package for supporting Magic leap, which overrides and breaks some of the other AR packages and scripts. 
	- If you are using Android or the simulator, select the "**Google ARCore XR Plugin**" package
	- If you are using iOS, select the "**Apple ARKit XR Plugin**" package.
	- Both these packages will install "**ARFoundation**" as a dependency, the main library Unity uses to create cross platform AR apps.
11. Restart the editor. 
	- If you see this warning, select "Yes"
	<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab1_Images/Screenshot%202024-12-16%20at%2014.21.02.png" width="20%">
12. Go to Edit > Project Settings
13. Select 'Player' from the menu on the left
14. At the top put in a company name and a product name. 
15. At the top you should see the Apple or Android logo. Under Other Settings we'll need to change some settings
	- For iOS
		- Find "Overide Default Bundle Identifier", and uncheck the box.
		- Scroll down to "Minimum iOS Version". make sure it is "11.0" or greater.
		- Check the box next to "Requires ARKit Support"
	- For Android
		- Scroll down to Identification > Minimum API Level. Set it to "API level 25"
		- Scroll up to 'Rendering' and un-check "Auto Graphics API"
		- Remove "Vulkan" from the list of graphics APIs by selecting it and clicking the minus button in the bottom right corner
		- Scroll down to Configuration > Scripting backend. Make sure it is IL2CPP
		- Scroll down to Android Application Configuration > target architectures, then ensure both ARMv7 and ARM64 are enabled
16. Still in the Project Settings window, select "XR Plug-in Management" from the menu on the left
	- For iOS
		- Select the iOS tab (Apple logo) and check "Apple ARKit" under Plug-in providers
	- For Android
		- Select the Android tab (Android logo) and check "Google ARCore" under Plug-in providers
	- For Simulator
		- Select the Windows, Mac, Linux tab (Pc monitor logo), and check "XR Simulation"
17. Close the Project Settings window.

Your project folder is now setup for AR development!

### XR Simulator Only
[Documentation](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.3/manual/xr-simulation/simulation-getting-started.html)

Back in the editor, go to the top bar and navigate to Window > XR > AR Foundation > XR Environment to open the [XR Environment view](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.3/manual/xr-simulation/simulation-xr-environment-view.html).
- Start the sim by pressing the play button at the top of the editor.
- To Navigate, hold right click to look around, and use WSAD to move around.
From this moment on, if using the simulater, ignore any instructions that relate to building and running the app on a smartphone.

### Unity Editor Layout
The below image labels the different windows of the unity editor. I'll be using the terms shown throughout the lab instructions, so take a second to familiarise yourself.

<img src="https://unity-connect-prd.storage.googleapis.com/20220606/learn/images/7fabb375-5282-4852-9ecf-d8acc254052b_EditorExplore.png" width="70%">

## Adding the necessary XR assets
One way to add objects to Unity scene is by right clicking (or ctrl+click on mac) on the Hierarchy window, then selecting from the options at the bottom of the contet menu.
1. In the Hierarchy window on the left of the editor, delete the main camera object.
2. Right click and add an **ARSession**, then an **XR origin** to the scene hierarchy. XR origin is the starting position of your camera. 
	<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab1_Images/Screenshot%202024-12-16%20at%2014.49.43.png" width="30%">
3. Right click again and add a *3D Object > Cube* to the scene.
4. Click the cube, then click on the blue arrow and drag the cube away from the XR origin (just a little bit).
5. While the cube is still selected, go to the Inspector on the right of the editor. Under 'Transform' set the x, y and z scale of the cube to be 0.3. Your scene should look like this

	<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab1_Images/Screenshot%202024-12-16%20at%2015.00.52%2011.35.49.png" width="80%">
6. Save the scene (crtl+s linux & windows, cmd+s on Mac).
7. Go to the Project window. Under "Assets", you'll see a folder called "Settings". There, you'll see a few .asset files. Click on `Mobile_Renderer.asset`. In the inspecter, click "Add Render Feature", selecting "AR Background Renderer Feature".

	<img src="https://europe1.discourse-cdn.com/unity/original/4X/9/7/c/97cf59fe3817e17ece8cbd2a4e2d072e75f7ec14.jpeg" width="90%">
8. Next, go to File > Build Profiles again
9. On the left side panel, click "Scene List".  Click "Add Open Scene". This tells unity to include the scene we have modified in the build.  
10. Plug in your smartphone. If you haven't set it up for development yet, go back to [Device Requirements and Setup](https://github.com/SageRedmond/AR_Labs/wiki/Device-Requirements-and-Setup-(read-this-first)) to see how. Still on the Build Profiles window, select "Android" or "iOS" again, then click "Build and Run"
	- In the file explorer / finder window that opens, create a new folder called "Build", then choose it as the target folder.
	- (iOS Only) Whenever you rebuild to iOS, you'll have the option to either "Append" or "Replace" the folders contents. Choose append if you want the build to go quickly. Choose replace if you want to cleanly rebuild the project from scratch (Helpful if you added a new package or if you think something broke during a build). 
### (iOS only) The xcode project
The first time you build a project to iOS, the xcode build will inevitably fail. 
1. Select the red x in the top right corner of the xcode editor. Then click the issue from the panel on the left. (Should say "Unity-iPhone" requires a provisioning profile. Select a provisioning profile in the Signing & Capabilities editor.")
2. Check "Automatically manage signing"
3. Select yourself as the team

	<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab1_Images/Screenshot%202024-12-18%20at%2013.49.06.png" width="80%">
4. Press the play button or cmd+R to rebuild and run. Then wait

> You'll need to go through the above process every time you create a new scene for AR.

## Plane Detection
Now we are set up, lets to the most famous example of an AR application: *Placing objects on surfaces*
1. Delete the cube from the hierarchy window.
2. In the project window, right-click on "Assets" and create a new folder called "Prefabs".
3. In the hierarchy, right click, go to the XR section on the context menu, and create an "AR Default Plane"
4. Click and drag the AR default plane object from the hierarchy to the prefab folder
	- This creates a Prefab object
5. Click the XR Origin object in the hierarchy, then click "Add component" in the inspector window on the right.
	- Search for "AR Plane Manager"
6. Drag and drop the AR default plane prefab from the prefabs folder to the the "Plane Prefab" slot in the AR Plane Manager.

	<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab1_Images/Screenshot%202024-12-18%20at%2010.31.04.png" width="70%">
7. If you build and run that app now, the app will overlay planes it detects with the prefab.

## Placing an object
1. Click the XR Origin object again in the hierarchy, then click "Add component" in the inspector window in the right.
	- Search for "AR Raycast Manager"
2. Create a folder called "Scripts" in the project window (same way as you did with making the prefab folder). 
3. Right click in the Scripts folder and create a new "Monobehaviour script" (third option down under "Create") called "PlaceObject".
4. Open the script by double clicking. 
	- If the script opens as a word document, it means your OS has Word set as the default program for c-sharp files. **Do not edit the file in word**. Close it, then try reopening the file using
		- A basic text editor (notepad, notepad++, GEdit, Vim) 
		- A coding IDE (VScode, Visual Studios, etc).
5. Paste this script in:
```C#
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.InputSystem;
using UnityEngine.XR.ARFoundation;
using UnityEngine.XR.ARSubsystems;

/* 
RequireComponent ensures the object this script is attached to has
    an ARRaycastManager. 
If you haven't guessed it yet, we will be attaching this script to the XR Origin Object
*/
[RequireComponent(typeof(ARRaycastManager))]
public class PlaceObject : MonoBehaviour
{
    // The SerializeField attribute forces Unity to "serialize" a private field.
    // This makes it modifiable in the Editor's inspector window.
    [SerializeField] private GameObject m_objectPrefab;

    // A refrence to the component managing tapping on the screen
    private InputAction m_PressAction;

    private ARRaycastManager aRRaycastManager;
    private List<ARRaycastHit> m_hits = new List<ARRaycastHit>();

    private void Awake()
    {
        m_PressAction = new InputAction("touch", binding: "<Pointer>/press");

        // ctx: Context

        // If a touch has started, call OnPressBegin()
        m_PressAction.started += ctx =>
        {
            if (ctx.control.device is Pointer device)
            {
                OnPressBegin(device.position.ReadValue());
            }
        };

        // If a touch is being performed, call OnPress()
        m_PressAction.performed += ctx =>
        {
            if (ctx.control.device is Pointer device)
            {
                OnPress(device.position.ReadValue());
            }
        };

        // If a touch is stopped or canceled, call OnPressCancel()
        m_PressAction.canceled += _ => OnPressCancel();

        // While loading, store a refrence to the raycast manager
        // that is also attached to the object the script is on.
        aRRaycastManager = GetComponent<ARRaycastManager>();
    }

    private void OnEnable()
    {
        m_PressAction.Enable();
    }

    private void OnDisable()
    {
        m_PressAction.Disable();
    }

    private void OnDestroy()
    {
        m_PressAction.Dispose();
    }

    private void OnPress(Vector3 position)
    {
        // Cast a ray from the touched point on the screen.
        // If it touches an AR plane, append a valid hit to the "m_hits" array.
        if (aRRaycastManager.Raycast(position, m_hits, TrackableType.PlaneWithinPolygon))
        {
            foreach (ARRaycastHit hit in m_hits)
            {
                Pose pose = hit.pose;
                // "Instantiate" creates an object at the givin pose
                GameObject obj = Instantiate(original: m_objectPrefab, position: pose.position, rotation: pose.rotation);
            }
        }
    }

    private void OnPressBegin(Vector3 position) { }

    private void OnPressCancel() { }
}
```

5. Back to the editor, click the XR Origin object again in the hierarchy, then click "Add component" in the inspector window in the right.
	- Search for "PlaceObject"
6. Just like we did with the AR Default Plane prefab, we'll create a new prefab to use with the code. 
	- I created a small Cube object
	- For fun I then attached this script to the cube (not necessary for marks)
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

7. Add your new prefab to the Place Object script in the XR origin's inspector

	<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab1_Images/Screenshot%202024-12-18%20at%2012.16.45.png" width="70%">
8. Save your scene and build the project
9. Touch on a plane to place the cube

With that, you have completed Lab 1 🎉✨

Unity projects are large. If you want to decrease the size of a project, either to save space, or to push it to a remote repo with Git, the only folders you need are:
- Assets
- Packages
- ProjectSettings
The rest (e.g. the Library folder) can be ignored with a `.gitignore` or just deleted. They will be recreated whenever you open the project in the unity editor.


---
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
	-  Drag prefab you made for the plane detection part, to 'Wall and Roof Object Prefab' slot
	- Drag your newly made ArPlanePrefab into the 'Plane Object Prefab' slot
		<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab1_Images/Screenshot%202024-12-18%20at%2013.32.50.png" width="70%">
6. Build and Run the app