## Unity
In these labs, we will be using the **Unity editor 6.3.**  

### Installing the Unity Hub
Follow the instructions [here](https://docs.unity3d.com/hub/manual/InstallHub.html) to install Unity Hub. For Linux users, scroll down to "Install the Unity Hub on Linux" in the instructions. Make sure to restart your computer after instillation.
- When it opens, create or sign into a Unity account.
- You will be prompted to install the Unity 6 editor.
- Ensure you install the build support for the phone model you will be using (Android and iOS)

## Blender
- For lab 3 you will be using blender to clean up a photo-scanned 3d model. 
- Download instructions can be found [here](https://www.blender.org/download/)

## The Smartphone
- These labs allow students to use their personal smartphone.
- However, you must check first that your phone is compatible.
- If you want to use an Android phone, you can use any kind of computer.
- If you have an iPhone, **you must use a Mac computer** to complete this lab.
	- If your iPhone is version 26, your mac needs to be the latest version of macOS.
- Read on to check the requirements for your phone.
- If for any reason you can't use your phone for these labs, then you may use the [[#XR Simulator | XR Simulator]] to complete labs 1, 2, and 3. 
- Labs 4, 5, and 6 we will team people up or provide and android phone.

<img src="https://raw.githubusercontent.com/SageRedmond/AR_Labs/WikiImages/Images/iphoneAndroidDevComputer.png" width="70%">

---
## Android Requirements
- Android's library for augmented reality is called **ARCore**.
- Every phone that supports ARCore can be found [here](https://developers.google.com/ar/devices) (ctrl+f your phones model to see if it's on this list)
### Hardware Needs
To support AR, a device needs:
- A Camera
- An accelerometer
- A gyroscope
If you can't find your device on Google's list of supported devices, you can download the "Sensors" app from the google play store to confirm your devices hardware. 

Additional hardware:
- A cable that supports data transfer

### Software Needs
- Android 7.0 or newer
- Android support for your unity editor
### Android Dev Setup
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
---
## iOS
Apples version of an AR Library is called **ARKit** and has a lot more features, such as native body tracking, object tracking, and mesh reconstruction (if the device has a Lidar).

### Hardware needs
All iPhones since iPhone SE (3rd generation) support ARKit, but obviously the later the generation the better.
More recent phones include the Apple Neural Engine, which can enhance the performance of AR.
If your iPhone has a lidar scanner (pro models only), fantastic! Having one improves the effectiveness of AR scene tracking, and is useful in 3D scanning objects into a digital form.
### Software Needs
- iOS version 11.0 or newer
- Xcode 11.0 or newer
	- note you will need to sign into your apple account.
	- If you can't remember your password, just make a new account with your student email
	- The apple account you use to upload code does not need to be the same one you signed into the phone with.
- A Unity editor with iOS build support

### iOS Dev Setup
### Enabling Developer Mode
1. First, open XCode on your mac. Open a new project (or an existing project), then plug your phone in. 
	- At the top of Xcode, you should see some text saying your device has been detected or "caching debug symbols".
	- **This is the only way to get the option to turn on Developer mode to appear on the iPhone**.
2. Go to **Settings** on your iPhone
3. Go to **Privacy & Security**, then scroll down until you see "**Developer Mode**" (it'll have a icon of a hammer next to it)
4. Click it, then click the toggle to switch it on. You will be prompted to restart your iPhone. You should do so.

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

---
## XR Simulator
If you don't have an iPhone or Android device that is supported, you can do the first three labs by using Unity's built in XR Simulator. 
- Labs 4-6 will be done in pairs, and you can pair with someone who has a supported device.
- In the mean time, install Android support and use XR simulator related instructions in the lab sheets
- Ignore lab instructions related to changing settings for iPhone, or uploading code to a phone
- Setup instructions are under "Creating a new project" in the Lab 1 instructions