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
2. **This step is only if you are using iOS. Otherwise go to step 3**: As an extra step to the above, under **XR Plug-in Management**, click on **Apple ARKit**. Check the box next to **Face Tracking**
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

