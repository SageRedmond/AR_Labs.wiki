**Objective**: By the end of this lab, students should be able to anchor an AR object to an image. They then will learn how to track multiple images
**End product**: An app that tracks images and places AR objects on them

[Earth Asset](https://assetstore.unity.com/packages/3d/environments/landscapes/stylized-earth-94673)

[Image Tracking Unity Docs](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.1/manual/features/image-tracking.html)

Don't forget to click the play button on any gifs you see in these instructions.

## Part 1. Tracking a single Image
- Start by creating a new scene in the same unity project as the last lab (instructions below), or by creating a new project from scratch (the first steps from the last lab).
1. In the projects tab, there should be a folder called "Scenes". Right click inside it, then go Create \> Scene. Name it whatever you want
2. Delete the Main Camera, then create a new **ARSession** and **XR origin** object just like in the previous lab
3. Click on the XR Origin object to open it in the inspector
4. Click "**Add Component**", then select the "AR Tracked Image Manager".

![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Pasted%20image%2020250107153731.png)

5. In the assets folder, create a new folder called "Images"
6. Inside the Images folder, Right-click > Create > XR > "Reference Image Library"
7. Download the image of Earth from [this Wikipedia article](https://en.wikipedia.org/wiki/Earth). Drag the image into the Images Folder
8. Click the Reference Library, then click "**Add Images**" in the inspector, then drag the image of earth into the available slot

![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Pasted%20image%2020250107154841.png)

![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Pasted%20image%2020250107154858.png)

9. Check the "**Specify Size**" box, then put **0.3** for the physical size. Also rename the image to "**EarthImage**"
10. Go back to the XR Origin object, then drag the "Reference Library" object into the "**Serialized Library**" slot under **AR Tracked Image Manager** 

![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Pasted%20image%2020250107155335.png)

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
    - Right click in the Hierarchy tab and an empty object ("Create Empty"). Call it "**ImagePrefab**". **Reset its transform** by clicking the 3 dots beside it's transform component and selecting the object.
    - From the low poly earth folder in assets, drag the **lowpoly_earth_prefab** object under the newly created **ImagePrefab** object.
    - Click on **the earth object** in hierarchy (not in the scene as this may select the ImagePrefab object). The image the app will track will be open on your screen, so in the inspector do the following
	    - Set the **Y position coordinate to 0.3** (Moves the earth out from the screen) (make sure the X and Z are both 0)
	    - Set the **Y rotation to 270** and the **Z rotation to -90** (Rotates the earth so Africa is facing away from the image)
	    - Set the **X, Y, and Z** Scale to **0.1** (Makes the model smaller)
		- In the **LowPolyEarth** folder there is a script called "**EarthSpinScript**". Drag this to the inspector to attach it to the earth object.
	- Drag the **ImagePrefab** object into the **Prefabs folder** (create it in assets if you don't have one), then delete the original from the scene
14. Open up XR origin in the inspector, then drag the **ImagePrefab** into the **tracked image prefab** slot of the "**AR Tracked Image Manager**"![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab2_Gifs/Screen%20Recording%202025-01-09%20at%2013.39.12.gif)
15. Go to build settings. If you are using the same project from lab 1, make sure to remove the lab 1 scene from the list, then click "add open scene".
16. Build the app to your device
17. Open up [the earth image](https://upload.wikimedia.org/wikipedia/commons/thumb/9/97/The_Earth_seen_from_Apollo_17.jpg/1024px-The_Earth_seen_from_Apollo_17.jpg) on your screen, then point the app camera at it
### Result
The app will start tracking the earth image and will spawn the earth model above it.
It should be noted that the Unity docs say that providing a prefab to the Tracked Image Manager isn't the recommended way to place content in the world. 
The next part is a cleaner way of programmatically spawning in the AR objects, as well as a method of setting the app to try and track multiple images
## Part 2. Tracking Multiple Images
ARFoundation can track multiple images at a time. Instead of having 1 prefab to spawn on any recognised image, we are instead going to programmically select a prefab to spawn in.
1. Rename your ImagePrefab to "**EarthImage**" (the same name as the photo in the library)
2. Go to the XR origin object. Remove the prefab from the Tracked Image manager (by clicking the circle icon and selecting none). Also remove the **ImageRecognition** script.
3. Set "**Max Number Of Moving Images**" to **2**
4. Create a new script. Call it "**MultiImageTracking**". When it is loaded, paste in the following code:
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR;
using UnityEngine.XR.ARFoundation;

[RequireComponent(typeof(ARTrackedImageManager))]

public class MultiImageTracking : MonoBehaviour
{
    [SerializeField] private GameObject[] placeablePrefabs;

    private Dictionary<string, GameObject> spawnedPrefabs = new Dictionary<string, GameObject>();

    private ARTrackedImageManager trackedImageManager;

    private void Awake() {
        trackedImageManager = FindObjectOfType<ARTrackedImageManager>();

        //Pre-loading all the prefabs
        foreach(GameObject prefab in placeablePrefabs) {
            try {
                GameObject newPrefab = Instantiate(prefab, Vector3.zero, Quaternion.identity);
                newPrefab.name = prefab.name;
                spawnedPrefabs.Add(prefab.name, newPrefab);
            }
            catch (System.Exception e) {
                Debug.LogError("Instantiation failed: " + e.Message);
            }
            
            
        }
    }
    // Subscribe to Image Changed Event
    private void OnEnable() {
        trackedImageManager.trackedImagesChanged += OnImageChanged;
    }
    // Unsubscribe to Image Changed Event
    private void OnDisable() {
        trackedImageManager.trackedImagesChanged -= OnImageChanged;
    }
    // Respond to the Image Changed Event
    private void OnImageChanged(ARTrackedImagesChangedEventArgs eventArgs) {
        foreach(ARTrackedImage trackedImage in eventArgs.added) { //New Image Found
            UpdateImage(trackedImage);
        }

        foreach (ARTrackedImage trackedImage in eventArgs.updated) { //Existing image changed
            UpdateImage(trackedImage);
        }

        foreach (ARTrackedImage trackedImage in eventArgs.removed) { //Image tracking lost
            spawnedPrefabs[trackedImage.name].SetActive(false);
        }
    }

    private void UpdateImage(ARTrackedImage trackedImage) {
        string name = trackedImage.referenceImage.name;
        Debug.Log("IMAGE: " + trackedImage.referenceImage.name);

        //Get the transform of the detected image
        Vector3 position = trackedImage.transform.position;
        Quaternion rotation = trackedImage.transform.rotation;

        GameObject prefab = spawnedPrefabs[name]; //Refer to the prefab in our dictionary with the same name as the image
        prefab.transform.position = position;
        prefab.transform.rotation = rotation;
        prefab.SetActive(true);

        /* 
        This foreach loop makes sure only 1 model is active at a time.
        You can disable it if you want multiple objects acctive simultaneously
        */
        foreach(GameObject go in spawnedPrefabs.Values){
            if(go.name != name) {
                go.SetActive(false);
            }
        }
    }
}

```
4. Save the script, then go back to the Unity editor and attach the script to XR Origin
5. Expand **Placeable Prefabs**. Click the plus button, then drag the **EarthImage** prefab into the slot.![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab2_Gifs/Screen%20Recording%202025-01-10%20at%2014.35.15.gif)
6. Save the scene and build the project. The app should behave just like before, spawning an earth object above the image.
7. Go to [this link](https://assetstore.unity.com/packages/3d/characters/animals/animals-free-low-poly-asset-pack-by-ithappy-260727) and import the asset like before.
8. Open **ithhappy > Animals_FREE > Render_Pipeline_Converter**, then double click on "**URP_to_Built_In_source**". Click **import** on the window that pops up (this fixes the textures).
9.  Create an empty game object called "**TigerPrefab**" and reset it's transform. Open the **ithhappy > Animals_FREE > Meshes**, then drag the **Tiger_001** model under the **TigerPrefab** object in the hierarchy. Reset its transform too.
10. Click on the Tiger_001 part of the TigerPrefab and set it's transform like this:
	- Position -> X:0, Y: 0.03, Z:0
	- Rotation -> X:0, Y: 90, Z:90
	- Scale -> X:0.1, Y: 0.1, Z:0.1
11. Open **ithhappy > Animals_FREE > Animations > Other_Animations**. Click on **Tiger_001_run**, then check the box next to "**Loop Time**".
12. Click on **Tiger_001**, then drag the **Tiger_001_run** animation into it's inspector. This will attach an **Animator** component to the tiger![](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab2_Gifs/Screen%20Recording%202025-01-10%20at%2016.19.54.gif)
13. Drag the **TigerPrefab** object into the **Prefab folder** and then delete the original from the hierarchy.
14. Add the TigerPrefab to the placeable prefabs of the **Multi Image Tracking Script**, like we did with the EarthImage prefab.
15. Save the image from [this link](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b9/P.t.altaica_Tomak_Male.jpg/1280px-P.t.altaica_Tomak_Male.jpg) to the desktop then drag it into the projects **Images** folder .
16. Click on the image. In the inspector, expand advanced, then change the option next to "**Non-Power of 2**" to **None**. Click the apply button (The image would have been compressed into a square when it was imported. this changes it back to a rectangle).
17. Add the image of the Tiger to the **Reference Image Library**. Name it "**TigerPrefab**". Specify it's size and set **x to 0.3**. The Y part should autofill.
18. Build and Run the project.
### Result
When you point the phone at the picture of earth, you should see a rotating planet. When you switch to the tiger image, you should see a 3D tiger running.