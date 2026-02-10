**Objective**: By the end of this lab, students should be able to anchor an AR object to an image. They then will learn how to track multiple images
**End product**: An app that tracks images and places AR objects on them

Note that this lab contains 2 optional extensions. Only Part 1 needs to be completed to get full marks.

[Image Tracking Unity Docs](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.1/manual/features/image-tracking.html)

Don't forget to click the play button on any gifs you see in these instructions.
## Part 1. Tracking a single Image
- Start by creating a new scene in the same unity project as the last lab (instructions below), or by creating a new project from scratch (the first steps from the last lab).
1. In the projects tab, there should be a folder called "Scenes". Right click inside it, then go Create \> Scene. Name it whatever you want. Double-click on the newly created scene to open it.
2. Delete the Main Camera, then create a new **ARSession** and **XR origin** object just like in the previous lab
3. Click on the XR Origin object to open it in the inspector
4. Click "**Add Component**", then select the "AR Tracked Image Manager".

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Pasted%20image%2020250107153731.png" width="40%">

5. In the assets folder, create a new folder called "Images"
6. Inside the Images folder, Right-click > Create > XR > "Reference Image Library"
7. Download the image of Earth using the below command in the terminal. Drag the downladed image into the "Images" folder you just made in Unity.

``` BASH
curl -o The_Blue_Marble.jpg https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab2_Planet_Images/The_Blue_Marble%2C_AS17-148-22727.jpg
```

8. Click the Reference Library, then click "**Add Images**" in the inspector, then drag the image of earth into the available slot

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Pasted%20image%2020250107154841.png" width="50%">

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Pasted%20image%2020250107154858.png" width="50%">

9. Check the "**Specify Size**" box, then put **0.3** for the physical size. 
	- Also rename the image to "**EarthImage**"
	- By adding the physical size, you are saying "This image will be 30 x 30 cm in real life", which will allow the image tracker to estimate the distance to the image better.
10. Go back to the XR Origin object, then drag the "Reference Library" object into the "**Serialized Library**" slot under **AR Tracked Image Manager** 
<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Pasted%20image%2020250107155335.png" width="70%">

11. In your scripts folder, create a new C# monobehaviour script called "ImageRecognition". Paste the following code in:
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR;
using UnityEngine.XR.ARFoundation;

[RequireComponent(typeof(ARTrackedImageManager))]
public class ImageRecognition : MonoBehaviour
{
    [SerializeField]
    private ARTrackedImageManager m_imageTracker;

    // Grap the ARTrackedImageManager upon attahcing this script to XROrigin
    void OnValidate()
    {
        m_imageTracker = gameObject.GetComponent<ARTrackedImageManager>();
    }

    private void Awake()
    {
        if (m_imageTracker == null)
        {
            m_imageTracker = gameObject.GetComponent<ARTrackedImageManager>();
        }
    }

    private void OnEnable()
    {
        m_imageTracker.trackablesChanged.AddListener(OnImageChanged);
    }

    private void OnDisable()
    {
        m_imageTracker.trackablesChanged.RemoveListener(OnImageChanged);
    }

    private void OnImageChanged(ARTrackablesChangedEventArgs<ARTrackedImage> args)
    {
        foreach (var trackedImage in args.added)
        {
            Debug.Log(trackedImage.name);
        }
    }
}
```
- This script subscribes OnImageChanged() to the 'trackablesChanged' publisher, which triggers whenever a change in the state of a tracked image changes.
- This publisher is the bases behind all Image tracking applications. In this example, we are printing the name of the tracked image.

12. Open [this link to the unity asset store](https://assetstore.unity.com/packages/3d/environments/planets-of-the-solar-system-3d-90219) to get a model of earth
	- Sign in to your Unity Account
	- On the **Planets of the Solar System 3D** page, click "**Add to My Assets**"
	- Back in Unity, open up the package manager by clicking Window>Package Management> Package Manager in the top bar
	- Switch the mode to "My assets", then find "**Planets of the Solar System 3D**". Download it, then click "**import**"
	- The window that pops up lists everything in the package, letting you pick and choose what to add to your prokect. Just click **import** again with all selected.
13. Next we will make the tracked image prefab
	- Right click in the Hierarchy tab and an empty object ("Create Empty"). Call it "**EarthImage**" (same as what we called the image in step 9). 
	- Click on the new ImagePrefab object in the Hierarchy, go to it's *Transform* component in the inspector window, click the 3 dots ("⋮") on the right, then click "**Reset Transform**"
	- In the project window, go to the new Planets of the Solar System 3D folder.
	- Go to the Geomtry/ folder and find the **Earth** model. 
	- Drag it from the project window to the EarthImage object we just made in the hierarchy. This adds the earth model to EarthImage as a child object. 
	- Click on **the earth object** in hierarchy (not in the scene as this may select the ImagePrefab object). Because we don't want half the earth model to be inside the table or the screen the tracked image will be on, lets move it a little
		- Set the **Y position coordinate to 0.3** (Moves the earth out from the screen) (make sure the X and Z are both 0)
		- Set the **X rotation to 90** and the **Z rotation to -90** (Rotates the earth so Africa is facing away from the image)
		- Set the **X, Y, and Z** Scale to **0.1** (Makes the model smaller)
	- Drag the **EarthImage** object into the **Prefabs folder** (create it in assets if you don't have one), then **delete the original** from the scene.
14. Open up XR origin in the inspector, then drag the **ImagePrefab** into the **tracked image prefab** slot of the "**AR Tracked Image Manager**"

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab2_Gifs/Screen%20Recording%202025-01-09%20at%2013.39.12.gif"  width="90%">

15. Build and run your app
	- Remember in Build Profiles to add the open scene, making sure that the image tracking scene we have just made is the only scene listed.
	- If using the XR Simulator, skip step 16 and read the "Images in the XR Simulator" instructions below first
16. Open up [the earth image](https://upload.wikimedia.org/wikipedia/commons/thumb/9/97/The_Earth_seen_from_Apollo_17.jpg/1024px-The_Earth_seen_from_Apollo_17.jpg) on your screen, then point the app camera at it.

### Images in the XR Simulator:
(These instructions are only if you are using the XR Simulator for this lab)
1. Open the XR Environment view.
2. On the top bar of the scene, make sure DefualtSimulationEnvironment is selected
3. On the right side of the top bar, there is a symbol of a pencil with a plus icon. Click it, then click "dublicate environment"
	- Name it "ImageTrackingLab"
4. In the hierarchy, you should that it has changed, with "ImageTrackingLab" at the top in blue. This is prefab edit mode. 
5. Find and select "**Simulated Tracked Image**".
6. In the inspector, there will be a component called "Simulated Tracked Image (Script)". It will have an element called "Image". Press the little circle icon (pictured below), and change the image to our image of earth.

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab2_Gifs/Lab2_XRSim_ChangeImage.png"  width="70%">

7. Exit prefab edit mode by clicking the back arrow on the left of the blue "ImageTrackingLab" title in the hierarchy

### Result
The app will start tracking the earth image and will spawn the earth model above it.
It should be noted that the Unity docs say that providing a prefab to the Tracked Image Manager isn't the recommended way to place content in the world. 
The next part is a cleaner way of programmatically spawning in the AR objects, as well as a method of setting the app to try and track multiple images

## Optional Part 2. Tracking Multiple Images
ARFoundation can track multiple images at a time. Instead of having 1 prefab to spawn on any recognised image, we are instead going to programmically select a prefab based on the detected image.
1. Go to the XR origin object. Remove the prefab from the Tracked Image manager (by clicking the circle icon and selecting none). Also remove the **ImageRecognition** script.
2. Set "**Max Number Of Moving Images**" to **2**
3. Create a new script. Call it "**MultiImageTracking**". Paste in the following code:
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR;
using UnityEngine.XR.ARSubsystems;
using UnityEngine.XR.ARFoundation;

[RequireComponent(typeof(ARTrackedImageManager))]
public class MultiImageTracking : MonoBehaviour
{
    [SerializeField]
    private ARTrackedImageManager m_imageTracker;

    [SerializeField]
    private GameObject[] placeablePrefabs;

    private Dictionary<string, GameObject> spawnedPrefabs = new Dictionary<string, GameObject>();

    // Grap the ARTrackedImageManager upon attahcing this script to XROrigin
    void OnValidate()
    {
        m_imageTracker = gameObject.GetComponent<ARTrackedImageManager>();
    }

    private void Awake()
    {
        if (m_imageTracker == null)
        {
            m_imageTracker = gameObject.GetComponent<ARTrackedImageManager>();
        }

        //Pre-loading all the prefabs
        foreach (GameObject prefab in placeablePrefabs)
        {
            try
            {
                GameObject newPrefab = Instantiate(prefab, Vector3.zero, Quaternion.identity);
                newPrefab.name = prefab.name;
                spawnedPrefabs.Add(prefab.name, newPrefab);
                newPrefab.SetActive(false);
            }
            catch (System.Exception e)
            {
                Debug.LogError("Instantiation failed: " + e.Message);
            }
        }
    }

    private void OnEnable()
    {
        m_imageTracker.trackablesChanged.AddListener(OnImageChanged);
    }

    private void OnDisable()
    {
        m_imageTracker.trackablesChanged.RemoveListener(OnImageChanged);
    }

    private void OnImageChanged(ARTrackablesChangedEventArgs<ARTrackedImage> eventArgs)
    {
        foreach (ARTrackedImage trackedImage in eventArgs.added)
        { //New Image Found
            UpdateImage(trackedImage);
        }

        foreach (ARTrackedImage trackedImage in eventArgs.updated)
        { //Existing image changed
            UpdateImage(trackedImage);
        }

        foreach ((TrackableId _, ARTrackedImage trackedImage) in eventArgs.removed)
        { //Image tracking lost
            spawnedPrefabs[trackedImage.name].SetActive(false);
        }
    }

    private void UpdateImage(ARTrackedImage trackedImage)
    {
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
        foreach (GameObject go in spawnedPrefabs.Values)
        {
            if (go.name != name)
            {
                go.SetActive(false);
            }
        }
    }
}
```

4. Save the script, then go back to the Unity editor and attach the script to XR Origin
5. Expand **Placeable Prefabs**. Click the plus button, then drag the **EarthImage** prefab into the slot.

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab2_Gifs/Screen%20Recording%202025-01-10%20at%2014.35.15.gif"  width="70%">

6. Just like with the earth image, use the below command to download a picture of Jupiter.

```bash
curl -o Jupiter_OPAL_2024.png https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab2_Planet_Images/Jupiter_OPAL_2024.png
```

7. Exact same way as with the Earth image, add the Jupiter image to the Refrence library. Make sure to name it "JupiterImage".
8. Create a "JupiterImage" object prefab, again similar to the way you made the "EarthImage" prefab before. 
	- Instead of going to Geometry folder to get the model, a Jupiter model can be found in **Planets of the Solar System/Prefabs**
9. Once finished, add the new prefab to **Placeable Prefabs**. 
10. Build and run the app
	- If you are using the XR simulator, we will need to modify the ImageTrackingLab by clicking the pencil icon again, then clicking "edit environment".
	- Select the **Simulated Tracked Image** object, dublicate it (ctrl + D or cmd + D), then change it's image to the one of Jupiter. 
		- If both images in the scene change, do not worry. Once you hit play, both images will be set correctly. One of Jupiter, and one of Earth.

## Optional Part 3: Make them spin!
1. Create a new script called "**PlanetSpinScript**". Paste in the following:
```c#
using UnityEngine;
using System.Collections;

public class PlanetSpinScript : MonoBehaviour
{
    public float speed = 10f;

    void Update()
    {
        transform.Rotate(Vector3.up, speed * Time.deltaTime, Space.World);
    }
}
```
2. In the project window, go to your Prefabs folder, then double click one of your prefabs (e.g. EarthImage). 
	- This will open the Prefab in the hierarchy for editing
3. Attach the PlanetSpinScript to the Earth model (**Not the parent object**)
4. Exit prefab editing by clicking the back arrow above the hierarchy.
5. Do the same for the JupiterImage Prefab