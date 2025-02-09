## Unity
In these labs, we will be using the **Unity editor 2023.20.2.** The reason we are not using the latest version, Unity 6, is because I've never used it and therefore I can't predict what the issues will be.  

### Installing the Unity Hub
Follow the instructions [here](https://docs.unity3d.com/hub/manual/InstallHub.html) to install Unity Hub. For Linux users, make sure to restart your computer after instillation. 
- When it opens, create or sign into a Unity account.
- You will be prompted to install the Unity 6 editor. **Don't**.

### Installing the right Unity Editor
Once you have unity hub installed, go to [here to get the correct editor version](https://unity.com/releases/editor/whats-new/2023.2.20). 
- Click the "**INSTALL ->"**. You will be directed to the unity hub
- **Important**: Make sure to select the build supports you'll need. Since you are downloading the editor from the internet (rather than the hub), you won't be able to add modules later.
- Once you've selected the right build support, go ahead and install

If you already installed Unity 6, don't worry. Install 2023.20.2 and make sure to not use Unity 6 when making a new project. 
## Android
- Android's library for augmented reality is called **ARCore**.
- Every phone that supports ARCore can be found [here](https://developers.google.com/ar/devices)
### Hardware Needs
To support AR, a device needs:
- A Camera
- An accelerometer
- A gyroscope
If you can't find your device on Google's list of supported devices, you can download the "Sensors" app from the google play store to confirm your devices hardware. 
Additional hardware:
- A cable for data transfer

### Software Needs
- Android 7.0 or newer
- Android Studio
- Android support for your unity editor
### Setup
#### Enable Developer Mode
This may not work for all devices. If it doesn't, I'd search "how to enable developer mode for \<your-device\>" 
1. Open the **Settings** app
2. Go to "**About Phone**"
3. Search around for the phones **build number**. 
4. Click the build number **7-10 times** in a row
5. Follow the on screen steps to enable developer mode

#### Enable USB Debugging
After enabling Developer mode, a new "**Developer Options**" menu will be available in settings.
- Scroll down to the **USB debugging** toggle and make sure it is enabled
- Optional: If you don't want the screen to turn off while you are developing, enable "**Stay awake**".
#### To upload code to your phone
1. Switch the USB mode on the phone to either "File Transfer" or "PTP"
2. Plug the phone into the computer
3. Follow the prompt on the phone screen to trust the computer
## iOS
Apples version of an AR Library is called **ARKit** and has a lot more features, such as native body tracking, object tracking, and mesh reconstruction (if the device has a Lidar).

### Hardware needs
All iPhones since iPhone SE (3rd generation) support ARKit, but obviously the later the generation the better.
More recent phones include the Apple Neural Engine, which can enhance the performance of AR.
Pro versions of iPhones are the best devices for building AR. Not only do they have the best hardware and long term support, they also include an additional tool - **a LiDAR** scanner. Having one improves the effectiveness of AR scene tracking, and is useful in 3D scanning objects into a digital form.

### Software Needs
- iOS version 11.0 or newer
- Xcode 11.0 or newer
	- note you will need to sign into your apple account.
	- If you can't remember your password, just make a new account with your student email
	- The apple account you use to upload code does not need to be the same one you signed into the phone with.
- A Unity editor with iOS build support

### Setup
### Enabling Developer Mode
1. First, open XCode on your mac. Open a new project (or an existing project), then plug your phone in. 
	- At the top of Xcode, you should see some text saying your device has been detected or "caching debug symbols".
	- **This is the only way to get the option to turn on Developer mode to appear on the iPhone**.
1. Go to **Settings** on your iPhone
2. Go to **Privacy & Security**, then scroll down until you see "**Developer Mode**" (it'll have a icon of a hammer next to it)
3. Click it, then click the toggle to switch it on. You will be prompted to restart your iPhone. You should do so.

#### Trust this Computer
- You may get a prompt to **trust your mac**. Just enter your iPhones pin to do so. 
- If it doesn't appear to work, just plug-out and plug back in your iPhone to make the prompt appear again.
	- If it doesn't work the first time, it will work the second time
#### Untrusted developer
If you see a prompt either on your mac's screen or on the iPhone's screen saying something like "untrusted developer" or "could not verify certificate", follow these steps:
1. First, make sure you have an internet connection. Try uploading your app again. If it still doesn't work, move on to step 2.
2. Go to Settings
3. Go to **General**>**VPN & Device Management**
4. Under "**Developer App**", you should see  the email of your apple account. Click it
5. On the next screen. there will be some blue text asking if you want to trust this developer. Do it
Code upload should now work