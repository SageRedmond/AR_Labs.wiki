**Objective**: By the end of this lab, students should be able to anchor an AR object to an image. They then will learn how to track multiple images
**End product**: An app that tracks images and places AR objects on them

[Earth Asset](https://assetstore.unity.com/packages/3d/environments/landscapes/stylized-earth-94673)
[Image Tracking Unity Docs](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.1/manual/features/image-tracking.html)

## Method
- Start by creating a new scene in the same unity project as the last lab (instructions below), or by creating a new project from scratch (the first steps from the last lab).
### Setting the scene
1. In the projects tab, there should be a folder called "Scenes". Right click inside it, then go Create \> Scene. Name it whatever you want
2. Delete the Main Camera, then create a new **ARSession** and **XR origin** object just like in the previous lab
3. Click on the XR Origin object to open it in the inspector
4. Click "**Add Component**", then select the "AR Tracked Image Manager" ![[Pasted image 20250107153731.png]]
5. In the assets folder, create a new folder called "Images"
6. Inside the Images folder, Right-click > Create > XR > "Reference Image Library"
7. Download the image of Earth from [this Wikipedia article](https://en.wikipedia.org/wiki/Earth). Drag the image into the Images Folder
8. Click the Reference Library, then click "**Add Images**" in the inspector, then drag the image of earth into the available slot![[Pasted image 20250107154841.png]]![[Pasted image 20250107154858.png]]
9. Check the "**Specify Size**" box, then put **0.3** for the physical size. Also rename the image to "**EarthImage**"
10. Go back to the XR Origin object, then drag the "Reference Library" object into the "**Serialized Library**" slot under **AR Tracked Image Manager** ![[Pasted image 20250107155335.png]]
11. Create a new C# script called "ImageRecognition". Paste the following code in:
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR;
using UnityEngine.XR.ARFoundation;

public class ImageRecognition : MonoBehaviour
{
    private ARTrackedImageManager aRTrackedImageManager;

    private void Awake(){
        aRTrackedImageManager = FindObjectOfType<ARTrackedImageManager>();

    }

    private void OnEnable(){
        aRTrackedImageManager.trackedImagesChanged += OnImageChanged;
    }

    private void OnDisable(){
        aRTrackedImageManager.trackedImagesChanged -= OnImageChanged;
    }

    private void OnImageChanged(ARTrackedImagesChangedEventArgs args){
        foreach(var trackedImage in args.added){
            Debug.Log(trackedImage.name);
        }
    }
}
    
```
- This script subscribes to to the 'trackedImageChanged' publisher, which triggers whenever a change in the state of a tracked image changes.
- This publisher is the bases behind all Image tracking applications. In this example, we are printing the name of the tracked image.
12. Open [this link](https://assetstore.unity.com/packages/3d/environments/landscapes/stylized-earth-94673) to the unity asset store to get an earth model
	- Sign in to your Unity Account
	- Click "Add to My Assets"
	- Open up the package manager in Unity by clicking Window>Package Manager in the top bar
	- Switch the mode to "My assets", then find "**stylised earth**". Download it, then click "**import**"
	- Click **import** again in the window that pops up
13. Next we will make the tracked image prefab
    - Right click in the Hierarchy tab and an empty object ("Create Empty"). Call it "**ImagePrefab**"
    - From the low poly earth folder in assets, drag the **lowpoly_earth_prefab** object under the newly created **ImagePrefab** object.
    - Click on **the earth object** in hierarchy (not in the scene as this may select the ImagePrefab object). The image the app will track will be open on your screen, so in the inspector do the following
	    - Set the **Y position coordinate to 0.3** (Moves the earth out from the screen) (make sure the X and Z are both 0)
	    - Set the **Y rotation to 270** and the **Z rotation to -90** (Rotates the earth so Africa is facing away from the image)
	    - Set the **X, Y, and Z** Scale to **0.1** (Makes the model smaller)
		- In the **LowPolyEarth** folder there is a script called "**EarthSpinScript**". Drag this to the inspector to attach it to the earth object.
	- Drag the **ImagePrefab** object into the **Prefabs folder** (create it in assets if you don't have one), then delete the original from the scene
14. Open up XR origin in the inspector, then drag the **ImagePrefab** into the **tracked image prefab** slot of the "**AR Tracked Image Manager**"![[Screen Recording 2025-01-09 at 13.39.12.gif]]
15. Go to build settings. If you are using the same project from lab 1, make sure to remove the lab 1 scene from the list, then click "add open scene".
16. Build the app to your device
17. Open up [the earth image](https://upload.wikimedia.org/wikipedia/commons/thumb/9/97/The_Earth_seen_from_Apollo_17.jpg/1024px-The_Earth_seen_from_Apollo_17.jpg) on your screen, then point the app camera at it

## Tracking Multiple Images
ARFoundation can track multiple images at a time. Instead of having 1 prefab to spawn on any recognised image, we are instead going to programmically select a prefab to spawn in.
1. Rename your ImagePrefab to "**EarthImage**" (the same name as the photo in the library)
2. Go to the CR origin. Remove the prefab from the Tracked Image manager (by clicking the circle icon and selecting none). Also remove the **ImageRecognition** script.
3. Create a new script. Call it "**MultiImageTracking**"