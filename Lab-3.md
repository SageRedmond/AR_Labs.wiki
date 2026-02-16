**Before Starting**: This lab will begin with a practical demonstration of how to conduct a photoscan. After that, you will each be invited up one at a time to scan an object.

**Objective**: By the end of this lab, students will have scanned a real world object and brought it into the real world. They will also learn how to clean up the models in blender and to optimize them for use in AR applications.
**End product**: A modified version of the lab 1 app that will place the scanned object onto.

For this lab, you will need:
- An android or iOS phone/tablet with the **Scaniverse** app installed
- Blender 4.0 or better on your computer

## Introduction
3D Scanning is a useful skill to have in your toolbox as an XR developer. It can be used to create highly detailed assets that would normally be time-consuming to produce in 3D sculpting software. There are a couple ways it can be done:
- Manually, using a camera and a programme like Reality Capture or Meshroom.
- Using an app that does the post-processing for you.
There are also different methods of processing the camera input and turning it into 3D models:
- Photogrammetry: The process of using multiple photos of a real-world object to produce a 3D mesh.
- Lidar: Light Detection and Ranging. Some apps use a combination of Lidar and Photogrammetry to produce incredibly high quality models.
- NeRF: Neural Radiance Fields. Uses a deep neural network to recreate a scene based on a video. NeRF can synthesize views of the object that may not have been captured, and can generate lighting and reflections for different times of day.
The models produced can be exported in a variety of file formats:
- OBJ
- FBX
- STL
- PLY

### 3D Scanning and Photogrammetry Apps
- **Polycam**: By default this is a just a photogrammetry app. However when used on an iPhone or iPad pro, Polycam can use the built-in lidar scanner to improve the quality of the scans. This is good for scanning interior spaces, which presents it's own challenges that will be covered in lab 4. 
	- Polycam is free to download, but a premium subscription is needed to export the models to a usable file format. 
	- More suitable to professionals and XR development.
- **Kiri**: Kiri is primarily used for photogrammetry, although it has the capability to use Lidar if it is available. Recently, Kiri has introduced NSR (Neural Surface Reconstruction), which uses NeRFs to make scans of featureless/shiny objects. 
	- Kiri has a very good freemium model. Without a subscription, you can export up to 3 models a week.
- **Scaniverse**: This is a free photogrammetry app for both Android and iOS. Scaniverse was acquired by Niantic (the makers of Pokémon Go) in 2021. Because the models created by the app are fairly good quality, and because the app does not require sign-in to use, we will be using it in the lab today.

### Photogrammetry Software
If you where to manually take the photos, for example using a DSLR camera, then these programmes can be used to create your model:
- Meshroom
- Reality Capture

## Photoscanning guidelines
1. Choosing a subject:
	- Choose an object that isn't glossy.
	- That has lots of detail.
	- That is lit with even light (outside on an overcast day is the best environment to conduct a scan).
	- That is isolated (so it can be captured from different angles). For small objects, try to prop them up on a tripod or a cardboard tube to make sure you can gather data about the underside.
2. Scanning Technique
	- Slowly orbit around the object, taking photos constantly
	- Take from low angles, medium angles, and high angles.
	- Try to capture every little piece of the object
	- Don't move the object. Some photogrammetry apps use SLAM to help with the reconstruction later. You want to make sure the object is still correctly orientated in relation to the SLAM map.
	- When changing height or angles, take photos as you move (to allow the computer to understand where the pictures are in relation to each other)
	<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/lab3_1.png"  width="90%">
	- Try to not go over the same area twice
	- Try to not have motion blur in any of the photo's
## Method
- Instructions are going to be based on using the Scaniverse app. This app will only work if your phone is AR compatible. 
- Kiri scans take too long to process.
### Getting the app and making a scan
1. First, install Scaniverse on your phone or tablet:
	- [Android Link](https://play.google.com/store/search?q=Scaniverse&c=apps&hl=en)
	- [iOS Link](https://apps.apple.com/ie/app/scaniverse-3d-scanner/id1541433223)
2. Swipe through the app intro (or read it if you like). Skip signing in for now.
3. Select the plus button, then choose **mesh**. Choose **Small Object** Make sure to read through the instructions.
4. Choose an object, then follow the photoscanning guidelines above to capture it. 
<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/lab3_2.png"  width="70%"> 
I chose my childhood crocodile teddy

5. From the library, export the object by clicking **Share > Export Model**
	- Select **FBX**
	- I'd save it **locally** rather than uploading to the cloud. The file will be big initially.
6. Transfer the file to your computer
	- If you're in the apple environment, you can use airdrop.
	- You could use onedrive, google drive, or transfer it using a cable.
### Cleaning up in Blender
Sometimes the generated model will include parts of the background or will have geometry coming off of it in weird places. In the example above, you can see that the table i scanned the object on was included. Blender is going to be used to clean up the model. 
If Blender is not already on your computer, you can find download instructions her: https://www.blender.org/download/.

**You do not need to get a completely cleaned scanned to get full marks for this sections. I just need to see that you are able to cut bits off a 3d scan before importing into Unity**

I'd recommend watching [this video by Peter France](https://youtu.be/6VjA9EfkFSc?si=LBDDcZU4DJlj972O](https://youtu.be/6VjA9EfkFSc?t=126)) and skipping to [2:10](https://youtu.be/6VjA9EfkFSc?si=JDqQisUeFk_oFKS0&t=130), because you will be able to see the keystrokes and selections he makes.
The video in summery:
1. Import the fbx or obj file into blender by clicking **File > Import > fbx/obj**.
2. Immediately add a "**Decimate Modifier**". Turn off "**Display**"(The icon of a screen), then set the ratio to **0.2** (Keep 20% of the vertices)
3. Switch to **edit mode**. Make sure you are in **vertex selection mode**, then click the '**k**' key for the **knife tool**.
4. Cut around the base of the object, then click enter
	- Esc to cancel, right click to end the current cut
5. Go to the **Vertex data window** and add a "**Vertex Group**". Call it "**Edge**"
6. Click the select button, then press the **H** key to hide the edge
7. Switch to **face selection mode**. 
8. Click a face on the object, then click **ctrl+L** to select every face attached to it.
	- If the ground around the object also gets selected, it means there are still faces connecting them. Go around the object deleting them (x key).
9. Go back into **vertex select mode**, select the **"edge" vertex group** and click **"alt+h" ("option+ h" on mac)**.  This unhides the edge.
10. Press **ctrl (option) + i** to invert your selection (select everything not connected to the object)
11. Press **x** to delete
12. You should be left with the object on its own
As an additional step, I would do the following:
- Select viewport overlays, then turn on **statistics**. 
- This will show you how many faces the object has
- Add another decimate modifier to the model, then play with the ratio until the number of faces is less than 10,000.
- This is to further reduce the size of the model, making it better for AR applications ([source](https://3d-ace.com/blog/polygon-count-in-3d-modeling-for-game-assets/))
After clean up, my model looks like this:

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/lab3_3.png"  width="70%">

### Exporting from Blender:
1. Go to **Object mode**, then make sure the **model is selected**
2. Click **File > Export > FBX**
3. Set Patch Mode to "**Copy**", then click the **button beside it** that reads "Embed textures" when hovering over it
4. Set the rest of the options like so:

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/lab3_4.png"  width="70%">

### Import the model into unity with it's textures:
1. Create a new Unity project or reuse the project from Lab 1.
	- If you made a new project, set it up **for placing objects in AR**. This time, instead of using a cube, we are going to use our new 3D model.
2. Import the Model into Unity by dragging and dropping it from the finder/file explorer into the **Assets tab**.
3. Click on the model, then click the buttons **"Extract Textures..."** and **"Extract Materials..."** in the inspector.
	- Save them to the same assets folder as the model
4. You may now add the model to the scene with it's textures in place. 
5. Create an empty object called ModelPrefab. Attach your model under it.
6. Drag the object from the hierarchy into the assets folder to create a prefab, then delete the original.
7. Click on the XR origin, then replace the cube prefab with the new **ModelPrefab**.
8. Build and run the app
By clicking on the detected planes, you will place your 3d model. Notice how the scale of the object has been preserved!
<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/lab3_5.png"  width="70%">