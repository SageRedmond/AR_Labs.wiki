**Objective**: By the end of this lab, you all should be able to make use of face-tracking to replace your face or add virtual objects to your face.
**End product**: An app that can augment a persons face

## Forward
Before you start the lab, I wanted to add a few quick things:
- Currently, AR Foundation targeting Android devices can only track a single face at a time.
- ARCore does not support eye tracking, only ARKit. Similarly, ARCore does not support blend shapes for the face like ARKit. All you get with ARCore at this time is a face mesh and tracking of three face regions, the nose tip, and the left and right forehead
- This results in ARKit and ARCore (i.e. iOS and Android) appling face meshes differently. iOS users you will notice that your face masks will have holes cut out for the eyes and mouth. Android users you won't see this. Instead your face mask will stretch as you open and close your mouth.
- ARCore Augmented Faces only works with the **Front Camera**
## Method
1. Make a new unity project and set it up for AR like in the previous labs:
	- Switch platform to either android or iOS.
	- Add the AR Foundation package and either the Google ARCore or Apple ARKit package to the project (**do not use the AR bundle**).
	- Restart the editor
	- Change player settings like in the lab 1 instructions.
	- Enable **ARCore** or **ARKit** support in **XR Plug-in Management** (in the project settings tab)
	- Delete the main camera from the view hierarchy
	- Add an **ARSession** and an **XR origin** to the scene hierarchy
	- Build and Run the project to confirm everything is working (i.e. the camera turns on)
2. **This step is only if you are using iOS. Otherwise go to step 3**: As an extra step to the above, under **XR Plug-in Management** in project settings, click on **Apple ARKit**. Check the box next to **Face Tracking**
3. On [the github page](https://github.com/SageRedmond/AR_Labs), there is a folder called **Lab5_Images**. Click into it and download the contents locally
4. In Unity, create a new folder called **Textures**. Drag and drop in the images you just downloaded

 <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab5_Images/Screenshot%202025-02-19%20at%2016.46.08.png" width="70%">

4. Click on the XR Origin in the inspector, then add an **AR Face Manager** component. Keep the max face count at 1.
5. Create another folder called **Materials**. Inside of it, **Right Click > Create > Material**. Name it **CartoonFaceMaterial**
	- **Warning**: Materials cannot be renamed once they are created. Make sure to name it as soon as you have made it
6. When you click on the material, look in the inspector for the word "Base Map". From your Textures folder, drag and drop the **cartoon** image into **the little grey square beside "Base Map"**
   (In my unity editor, i moved the project tab so it was beside the inspector, just to make the gif nicer. Thats why it's where it is)
   
  <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab5_Images/Screen%20Recording%202026-01-27%20at%2011.01.09.gif" width="70%">
  
7. In the Hierarchy tab, **Right Click > XR > AR Default Face**. Click on this newly made object, then take a look at the inspector
8. One of it's components is called **mesh renderer**. Under this component, there is property called Material. Drag and drop your **CartoonFaceMaterial** into **element 0**

    <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab5_Images/Screenshot%202025-02-19%20at%2017.04.54.png" width="70%">

9. Go to the **Prefabs** folder. 
10. From the Hierarchy, drag in your **AR Default Face** to create a prefab, then delete the original.
11. **Click on XR origin**, then in **AR Face Manager** drag and assign your **AR Default Face** prefab to the **Face Prefab** property
     <img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/Lab5_Images/Screenshot%202025-02-19%20at%2017.13.38.png" width="70%">

12. Finally, go to the **main camera object** that is under the **XR origin > Camera Offset**. One of it's components is called **AR Camera Manager**. Change the **Facing Direction** property from **World** to **User**. Also change the **Light Estimation** property to **Main Light Direction**.
13. Build and Run your app

### Optional Part 2 - Dynamically Change Face Filter
In this part, you are going to make multiple faces that you can swap between. We are also going to add a bit of UI.

#### Part 2.5 - Making the UI 
1. Start by **making a new scene**
	- Go to the Project Tab, 
	- Open the Assets > Scenes folder, 
	- Right click inside it > Create > Scene
	- Call it **Lab5_FaceChanger**
2. Set the scene up for AR with an ARSession and XROrigin.
3. Right Click in the Hierarchy tab, then select UI > Canvas
	- Two objects will be added to your view; **Canvas**; and **EventSystem**.
	- The former is where you will be adding your UI elements
	- The latter is for handling events, such as finger presses and swipes.
4. Switch over to the **game** tap.

![Screenshot 2025-03-01 at 15.18.24](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab5_Images/Screenshot%202025-03-01%20at%2015.18.24.png)

5.  At the top of the **game** tab, you should see the words "**Free Aspect**". Click on that, and from the list, select a screen size **close to your phones**. If you don't know what it is or how to find out, go with **1920x1080 Portrait** for now. 
	- We do this so that the canvas in our editor is the right size.
6. Switch back to the **Scene** tab.
7. Double click the **Canvas object** in the **Hierarchy**. The scene view should zoom out and centre on the canvas.
	- Yes, the UI of Unity apps are in the scenes themselves. And they are massive!
	- Despite this, the UI is invisible to the main game camera. So you don't see a giant version of your UI while looking around in AR.
8. After that, we need to align the editor camera to the UI. In the top right corner of the scene view you'll see a cube with some cones sticking out of it. Click the cone that is **on the opposite side of the cube to the blue cone.**
	- We are aligning the view to look in the +Z direction by clicking in the -Z cone.
	- By the way, the cube with cones is called the **Scene Gizmo**.

![Screenshot 2025-03-01 at 15.31.11](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab5_Images/Screenshot%202025-03-01%20at%2015.31.11.png)

9. Finally, click **the cube in the middle of the gizmo** to switch from **Perspective** mode to **Orthographic** Mode
10. Back to the Hierarchy tap, right click on the Canvas object > UI > Button - TextMeshPro
	- A small button will have appeared in the editor
11. In the Inspector, change it's **width** to **570** and it's **height** to **78** inside the "**Rect Transform**" component.
12. To the left of the "**Rect Transform**" component, there is a square with a red cross. Click on it.
	- We are setting the anchor point of the UI element.
13. In the window that pops up, there is a 3x3 grid in the middle. While holding **alt** (or **opt** on mac), click the bottom middle square.
	- This anchors the button to the bottom middle of the screen. Holding alt/opt also moves it there.

	![Screenshot 2025-03-01 at 15.43.01](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab5_Images/Screenshot%202025-03-01%20at%2015.43.01.png)

14. In the scene view, use the green arrow to move the button up slightly. It's not vital to do this, but it looks nicer.
15. In the Hierarchy, click **the arrow next to the button** to see it's child objects. Click on **Text (TMP)**.

    ![Screenshot 2025-03-01 at 15.53.03](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab5_Images/Screenshot%202025-03-01%20at%2015.53.03.png)

16. In the Inspector, under the **TextMeshPro - Text (UI)** component, click the box next to "**Auto Size**".

![Screenshot 2025-03-01 at 15.52.10](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab5_Images/Screenshot%202025-03-01%20at%2015.52.10.png)

17. In **the text box** above Auto Size, change the "Button" text to "**Swap Face**".

And that about does it for the UI! **Don't forget to save**.
#### Part 2 continued - Adding More Faces
1. Just like in part 1, add an **AR Face Manager** to the XR Origin. 
	- Assign the **AR Default Face** prefab
	- Set the **Maximum Face Count** to 1
	- Set the **Facing Direction** of the Main Camera to **User**
2. Like in the other labs, create a scripts folder in your assets folder.
3. Right click in this folder > Create > **C# Script**
	- Call it **FaceController**.
4. Paste in the following script, then save the file:
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.XR.ARFoundation;
using TMPro;

[RequireComponent(typeof(ARFaceManager))]
public class FaceController : MonoBehaviour
{
    [SerializeField] private Button swapFaceButton;

    private ARFaceManager arFaceManager;

    private int swapCounter = 0;

    [SerializeField] public FaceMaterial[] materials;

    void Awake(){
        arFaceManager = GetComponent<ARFaceManager>();

        //Subscribe the buttons to OnClick events
        swapFaceButton.onClick.AddListener(SwapFace);

        arFaceManager.facePrefab.GetComponent<MeshRenderer>().material = materials[0].Material; //Collect all the materials to be used
    }

    /// <summary>
    /// Cycle through the different face materials
    /// </summary>
    void SwapFace(){
        swapCounter = swapCounter == materials.Length - 1 ? 0 : swapCounter + 1; //Go through each material, then loop back to the beginning

        // For each tracked face (1 or more)
        foreach(ARFace face in arFaceManager.trackables){
            //Assign the next face material in the cycle
            face.GetComponent<MeshRenderer>().material = materials[swapCounter].Material;
        }
        //Change the text of the button to show the name of the current face material
        swapFaceButton.GetComponentInChildren<TMP_Text>().text = $"Face Material ({materials[swapCounter].Name})";
    }
}

/// <summary>
/// A custom type to hold both a material and a name to that material
/// </summary>
[System.Serializable] 
public class FaceMaterial
{
    public Material Material;
    public string Name;
}
```
5. Add the **FaceController** script to the XR Origin object.
6. Drag the **Button** we made earlier into the **Swap Face Button property** of the **FaceController**
   ![Screen Recording 2025-03-01 at 16.15.19](Screen%20Recording%202025-03-01%20at%2016.15.19.gif)
7. Still on the FaceController, click the arrow next to Materials. You'll see "List is Empty"
8. Click the plus button in the bottom right to add an Element
9. Now click the arrow next to the new Element.

![Screenshot 2025-03-01 at 16.20.29](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab5_Images/Screenshot%202025-03-01%20at%2016.20.29.png)

10. Drag in the **CartoonFaceMaterial** you made earlier to the **material part** of the **element**.
	- Type **"Cartoon"** into the **Name** part
11. We are going to make some more materials now:
	- Use **UV.png** to make a material exactly the same way as you did **Cartoon.png**
	- Make a new material called **AbstractMaterial**. Add **Abstract.png** to the **Albedo** box and Abstractnormal.png to the box labeled **"Normal Map"**. Click **yes** on the pop-up box asking if you want to mark the image as a normal map. This will give the mask a nice 3d texture.

	  ![Screenshot 2025-03-01 at 16.33.11](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab5_Images/Screenshot%202025-03-01%20at%2016.33.11.png)

	- Click faceMesh.png. In the inspector, check the box next to "**Alpha is Transparency**". Make a new material called **FaceMeshMaterial**. Assign faceMesh.png to the **Albedo**

	  ![Screenshot 2025-03-01 at 16.33.45](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab5_Images/Screenshot%202025-03-01%20at%2016.33.45.png)

12. Go back to the FaceController, then add your 3 new materials

    ![Screenshot 2025-03-01 at 16.36.18](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab5_Images/Screenshot%202025-03-01%20at%2016.36.18.png)

13. Replace the scene in Build Settings with your open scene, then build and run your app.