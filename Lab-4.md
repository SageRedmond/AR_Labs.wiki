[Immersal Developer Docs](https://developers.immersal.com/docs/)

## Introduction

Anchoring AR assets to an object or image in the real world is great for most applications, but the downside is that everything is relative to your starting position. Without storing some sort of scene context, the apps knowledge of the assets positions is destroyed when the app is closed. 
To create a persistent AR application, you'll need two things; a map, and a way to figure out where you are in said map.
Once you have a map, the position of placed objects are tied to the maps coordinate system, rather than being relative the XR origin. This opens up loads of different possibilities; Multiplayer AR, indoor-navigation, guided-tours, displaying information over machines in industrial settings, adding AR to spectator sports and other forms of entertainments, etc.
A map is usually a digital recreation of a location (a digital twin), with information embedded within that allows a localisation algorithm to determine where a device is. The best algorithms can also determine the pose of the device, which is essential for AR applications.

In this lab, you'll be shown how to build a persistent AR experience using an SDK called "Immersal". Immersal's localisation algorithm works by taking the current camera image, then comparing it to a visually mapped location. This type of localisation is also called a Visual Positioning System (VPS).

## Immersal
[Immersal Home Page](https://immersal.com/technology)

[Immersal Developer Docs](https://developers.immersal.com/docs/)

Once this lab is done, I highly recommend going through the developer docs and the samples included in the unity package. Some of the included scripts are useful across a range of applications!
## Quick Unity Hint
- It's handy to be able to move about a scene freely. Moving about a unity scene usually involves a combination of panning and rotating.
- However, if you hold right click, you can move about your scene freely using the W, A, S, D, Q, and E keys
	- W : Forward
	- A : Left
	- S : Back
	- D : Right
	- E : Up
	- Q : Down
- Give it a try. This way of moving is handier for room scale AR.
## Method 
### Part 1 - Adding Immersal to a project
1. Make a new unity project and set it up for AR like in the previous labs:
	- Switch platform to either android or iOS.
	- Add the AR Foundation package and either the Google ARCore or Apple ARKit package to the project (do not use the AR bundle).
	- Restart the editor
	- Change player settings like in the [lab 1 instructions].
	- Enable **ARCore** or **ARKit** support in **XR Plug-in Management** (in the project settings tab)
2. If you are using Unity 2022 or below, you will need to make sure the **_Visual Scripting_** package is upgraded to at least 1.9.5. You can check this by going into the _Package Manager_, selecting _Packages: In Project_, then scrolling down until you see _Visual Scripting_. Click _Version History_ and click **update**

![Screenshot 2025-01-27 at 15.51.12](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-01-27%20at%2015.51.12.png)
3. Still in the package manager, click the **+** button and select _"Add package from Git URL"_
	- Use this URL: `https://github.com/immersal/imdk-unity.git`

![Screenshot 2025-02-20 at 15.36.41](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-02-20%20at%2015.36.41.png)

4. Restart the editor again. A window should pop up saying **_Project Validation_**. If it doesn't, open it from the top bar of the unity window with **Immersal SDK > Project Validation**
![Screenshot 2025-02-20 at 14.52.40](Screenshot%202025-02-20%20at%2014.52.40.png)
	- Click **Fix all**

5. Go back to the Package Manager, then select the Immersal SDK. Click **Samples**, then click **import** next to _Core Samples_
   ![Screenshot 2025-02-20 at 15.41.20](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-02-20%20at%2015.41.20.png)
6. Back in the editor, open the **"SimpleSample"** in **Assets/Samples/Immersal SDK Core/2.1.0/Core Samples/Scenes/**
	- If a windows pops-up, do import TMP Essentials, but don't get the extras. Close that pop-up when your done.
7. Go to the [lab github repo](https://github.com/SageRedmond/AR_Labs). You should see a folder called **Lab4_MapData**. Download the contents of the folder locally
8. Back in Unity, create a folder called "MapFiles" within the assets folder . Drag in the "**116950-RoboticsLab-metadata.json**", the "**116950-RoboticsLab-sparse.ply**" and the "**116950-RoboticsLab.bytes**" files provided.
9. Find the **XR Space** object in the Hierarchy. Attached to it there should be a **XR Map** object. Click on it.
   ![Screenshot 2025-02-20 at 17.03.27](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-02-20%20at%2017.03.27.png)
10. In the Inspector, look for "**Local map File**". Drag and drop "**116950-RoboticsLab.bytes**" into slot beside "**Map File**.
    ![Screenshot 2025-02-20 at 17.07.26](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-02-20%20at%2017.07.26.png)
11. Go down to "**Add Visualisation**", select "**Load Local Sparse PLY**", and choose the "**116950-RoboticsLab-sparse.ply**" file. In the scene view window you should see a cloud of dots roughly in the shape of the Robotics lab. This is a point cloud, with all dots representing feature points the visual mapping algorithm detected. You can use this map as a reference for placing your objects.
12. Select the "**116950-RoboticsLab-vis**" object under the **XR Space** object, then set the **Render Mode** of the point cloud to **"Editor And Runtime"**.
    ![Screenshot 2025-02-20 at 17.10.11](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-02-20%20at%2017.10.11.png)
    ![Screenshot 2025-02-21 at 12.41.01 1](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-02-21%20at%2012.41.01%201.png)
13. Build and run the app. When you look around the lab with your phone, you should see the point cloud snap in place. 
	- This is the localisation algorithm at work.
#### Adding Content
1. Return the **Render Mode** of the 116950-RoboticsLab-vis object back to "**Editor Only**"
2. Under the **XR Space**, create an empty object called "**Content**".
3. Create a cube (or any 3D object you want. Maybe an animal from the Tracked Images lab with an animation playing?). 
4. Position the cube anywhere in the room. 
5. Drag the cube under the **Content** object to parent it. 
   ![Screenshot 2025-02-21 at 12.54.55](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-02-21%20at%2012.54.55.png)
6. Build and run the project
I tried to place the cube so that it was in the center of the room.
When the app localises, the cube should be in the spot you placed it! That cube will now persist in the space.
If someone else were to open a copy of your app on another device, both of you would see the cub in the exact same spot. Setup some multiplayer communication, can you could both move the cube around!

### Part 2 - Adding Occlusion
In it's current state, 3D objects you place in the scene will be visible through walls and desks. 
Both ARCore and ARKit support occlusion, by which we mean they create a depth map along side the point cloud, and any virtual content that would be behind a real world object gets occluded (Reality Blending in Pokemon go uses this concept). 

But this is processor intensive and hardware specific, and not great for room-scale applications anyway. So instead, we are going to use a trick.
If you use photogrammetry like in the last lab, we can create a 3D model of the room to use!
1. From [the labs github](https://github.com/SageRedmond/AR_Labs/tree/main/Lab4_MapData), download the "**RoboticsLab.fbx**" file.
2. Import it into your unity project, then extract the **material** and **textures**.
3. Under the "**Content**" object we made earlier, create a new **empty object** called **Room**.
4. Drag the robotics lab model under the **Room** object in the hierarchy. 

![Screenshot 2025-02-21 at 12.58.44](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-02-21%20at%2012.58.44.png)

5. Scale it (x, y and z to 96), rotate it, move it about until it **roughly** aligns with the point cloud. (Getting it exact is a long, painful process. Trust me. There is a way to work around it, but ask me about it when you are done the lab). The alignment process took me 5 minutes.
   ![Screenshot 2025-02-21 at 13.05.24](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-02-21%20at%2013.05.24.png)
6. With the room model selected in the hierarchy, rename it to "**RoboticsLab-Editor**"
7. Next right-click on it, then duplicate it. Rename the clone "**RoboticsLab-Occlusion**"

![Screenshot 2025-02-21 at 13.07.40](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-02-21%20at%2013.07.40.png)

8. Select **RoboticsLab-Editor**. Under it's name there is a drop-down for a _tag_. Change it from "**Untagged**" to "**EditorOnly**". 
	- This means that the model won't be included in the build of our app. It's a better reference for placing AR objects.
9. Create a folder called "_materials_". Inside this folder, **Right click > Create > Material**. Name it "**OcclusionSurface**"
10. Click on this material, then in the inspector, change the shader dropdown (under the materials name), to VR/SpatialMapping/Occlusion

![Screenshot 2025-02-21 at 13.11.13](https://github.com/SageRedmond/AR_Labs/blob/WikiImages/Images/Lab%204%20Images/Screenshot%202025-02-21%20at%2013.11.13.png)

11. Now click on the **RoboticsLab-Occlusion** object, then drag the new material into the inspector to apply it to the object. 
	- Alternatively, you can hide the **RoboticsLab-Editor** briefly by clicking the eye icon beside it in the **Hierarchy**, then drag the **OcclusionSurface** material onto the **RoboticsLab-Occlusion** object. Both ways work.
12. Hide the **RoboticsLab-Editor** object as it says above. You should see that **RoboticsLab-Occlusion** object has gone grey.
    ![Screenshot 2025-02-21 at 13.12.38](Screenshot%202025-02-21%20at%2013.12.38.png)
13. Move your 3D object behind something in the environment.
14. Build and Run
Now you should see that if you move the camera behind an a wall or one of the lab benchs in your scene, your 3D object should no longer be visible!