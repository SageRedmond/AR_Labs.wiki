## Introduction

Anchoring AR assets to an object or image in the real world is great for most applications, but the downside is that everything is relative to your starting position. Without storing some sort of scene context, the apps knowledge of the assets positions is destroyed when the app is closed. 
To create a persistent AR application, you'll need two things; a map, and a way to figure out where you are in said map.
Once you have a map, the position of placed objects are tied to the maps coordinate system, rather than being relative the XR origin. This opens up loads of different possibilities; Multiplayer AR, indoor-navigation, guided-tours, displaying information over machines in industrial settings, adding AR to spectator sports and other forms of entertainments, etc.
A map is usually a digital recreation of a location (a digital twin), with information embedded within that allows a localisation algorithm to determine where a device is. The best algorithms can also determine the pose of the device, which is essential for AR applications.

In this lab, you'll be shown how to build a persistent AR experience using an SDK called "Immersal". Immersal's localisation algorithm works by taking the current camera image, then comparing it to a visually mapped location. This type of localisation is also called a Visual Positioning System (VPS).

## Immersal
[Immersal Home Page](https://immersal.com/technology)
[Immersal Developer Docs](https://developers.immersal.com/docs/)

## Method 
### Part 1 - Adding Immersal to a project
1. Create a new project and set it up for AR.
2. This isn't in the developer docs, but you need to make sure the **_Visual Scripting_** package is upgraded to at least 1.9.5. You can check this by going into the _Package Manager_, selecting _Packages: In Project_, then scrolling down until you see _Visual Scripting_. Click _Version History_ and click **update**![[Screenshot 2025-01-27 at 15.51.12.png]]
3. Still in the package manager, click the **+** button and select _"Add package from Git URL"_
	- Use this URL: `https://github.com/immersal/imdk-unity.git`
4. Restart the editor again. A window should pop up saying **_Project Validation_**. If it doesn't, open it from **Immersal SDK > Project Validation**
	- Click **Fix all**
5. Go back to the Package Manager, then select the Immersal SDK. Click **Samples**, then click **import** next to _Core Samples_
6. Back in the editor, open the **"SimpleSample"** in Assets/Samples/Immersal SDK Core/2.0.0/Core Samples/Scenes/
	- When the windows pops-up, do import TMP Essentials, but don't get the extras. Close that pop-up when your done.
7. Create a folder called "MapFiles". Drag in the "**96011-UpstairsLab-metadata.json**", the "**96011-UpstairsLab-sparse.ply**" and the "**96011-UpstairsLab.bytes**" files provided.
8. Find the **XR Space** object in the Hierarchy. Attached to it there should be a **XR Map** object. Click on it.
9. In the Inspector, look for "**Load map**". Drag and drop "**96011-UpstairsLab.bytes**" into this slot.
10. Go down to "**Add Visualisation**", select "**Local PLY**", and choose the "**96011-UpstairsLab-sparse.ply**" file. In the scene view window you should see a cloud of dots roughly in the shape of the Robotics lab. This is a point cloud, with all dots representing feature points the visual mapping algorithm detected. You can use this map as a refrence for placing your objects.
11. Select the "**vis**" object under the **XR Space** object, then set the **Render Mode** of the point cloud to **"Editor And Runtime"**.
12. Build and run the app. When you look around the lab with your phone, you should see the point cloud snap in place. This is the localisation algorithm at work.
#### Adding Content
1. Return the **Render Mode** of the point cloud back to "**Editor Only**"
2. Under the **XR Space**, create an empty object called "**Content**".
3. Create a cube (or any 3D object you want. Maybe an animal from the Tracked Images lab with an animation playing?). 
4. Position the cube anywhere in the room. 
5. Drag the cube under the **Content** object to parent it. 
6. Build and run the project
When the app localises, the cube should be in the spot you placed it

### Part 2 - Adding Occlusion
In it's current state, 3D objects you place in the scene will be visible through walls and desks. 
Both ARCore and ARKit support occlusion, by which we mean they create a depth map in the background, and any virtual content that would be behind a real world object gets occluded. 
But this is processor intensive and not great for room-scale applications anyway. So instead, we are going to use a trick.
If you use photogrammetry like in the last lab, we can create a 3D model of the room to use!
1. Import the "**RoboticsLab.obj**" file, along with the **material** and **textures** files.
2. Extract textures and materials like before.
3. Place the room model into the scene. Scale it, rotate it, move it about until it **roughly** aligns with the point cloud. (Getting it exact is a long, painful process. Trust me. There is a way, but i'll talk about that later)
4. With the room model selected, rename it to "**RobotLab-Editor**"
5. Next right-click on it, then duplicate it. Rename the clone "**RobotLab-Occlusion**"
6. Select **RobotLab-Editor**. Under it's name there is a drop-down for a _tag_. Change it from "Untagged" to "EditorOnly". These means that the model won't be built out to our app. This is useful to do anything, as it's a better reference for placing AR objects.
7. Create a folder called "_materials_". Right click in that folder and create > Material. Name it "**OcclusionSurface**"
8. In the inspector, change the shader (under the materials name), to VR/SpatialMapping/Occlusion
9. Now click on the **RobotLab-Occlusion** object, then drag the new material into the inspector to apply it to the object. 
	1. Alternatively, you can hide the **RobotLab-Editor** briefly by clicking the eye icon beside it in the **Hierarchy**, then drag the **OcclusionSurface** material onto the **RobotLab-Occlusion** object.
10. You should the **RobotLab-Occlusion** object go grey.
11. Move your 3D object behind something in the environment.
12. Build and Run
Now you should see that if you move the camera behind an a wall in your scene, your 3D object should no longer be visible!


