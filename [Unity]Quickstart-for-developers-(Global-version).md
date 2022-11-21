
## Set up the development environment

Prepare development tools
*  BLOO Alice headset
*  PC： It is recommended that you use the Windows 10 operating system as the development environment.

Unity Editor

**The version should be 2020.3.16 or later.**
> Caution: 
> You MUST check all the options under Android Build Support(including Android SDK & NDK tools, OpenJDK). This will help you set up the environment required by Android development.

***
## Import the BLOO XR Integration Unity SDK

**When you download the latest Bloo XR Integration SDK:**

* Find and unzip the BlooXR SDK package and you will get a folder containing the **package.json file**.
* Create the 3D template project using the recommended version of the unity editor.
* From the **top menu bar**, select **Windows > Package Manager**.
* In the** Package Manager** window, click** + > Add package from disk.**
     > Click 'Yes' button, if the following prompts: ![image](https://user-images.githubusercontent.com/112045530/194691866-31aefb5b-72ff-44e4-ac23-24eca437053c.png)
* Select the **package.json file** and import it into the project.
    > When the package is imported, click the "Yes" button if the following prompt.
![image](https://user-images.githubusercontent.com/112045530/194691866-31aefb5b-72ff-44e4-ac23-24eca437053c.png)
* The BXR SDK Setting window appears. Complete the recommended configuration and check the box to click "Apply". The editor will continue to initialize the SDK and close the window when the initialization is complete.

> After importing, please make sure that **OpenXR Plugin** and **XR interaction Toolkit** are installed from the package manager of your project (**OpenXR Plugin must be version 1.3 and above**, the latest version is recommended; **XR Interaction Toolkit, the latest version is recommended**). 

***
## Configure settings

This topic describes how to configure necessary settings before app development. The following sections are divided based on the general order of operations:
* Enable the OpenXR module (Android)
* Select the target build platform
* Define other settings


### Enable the OpenXR module (Android)

Enable the OpenXR module by following these steps.
* Open the project in the Unity editor.
* From the top menu bar, select _**Edit > Project Settings.**_
* In the Project Settings window, click the _**XR Plug-in Management > Android Robot icon**_.
* Check the OpenXR
    > ![image](https://user-images.githubusercontent.com/112045530/194694269-9b49a9af-3c4c-463f-bb93-fde4bdb68088.png)<br/>
    > If the red mark icon appears after checking the OpenXR, click it to bring up the following prompt page, and click "Fix" or "Edit" to modify it<br/>
    > ![image](https://user-images.githubusercontent.com/112045530/194694290-296f5f1b-8b4b-43cb-a6cd-4fce117c07d2.png)
* Click the "OpenXR" option under the "XR Plug-in Management" option, switch the Android platform, and check the "OpenXR Feature Groups" column, check the "BlooXR Support" option.
    > ![image](https://user-images.githubusercontent.com/112045530/194696238-c3fe280f-7b68-4c9a-b511-39e44aa6f99c.png)<br/>
    > If the red mark icon appears after checking the option, click it to bring up the following prompt page, and click "Fix" or "Edit" to modify it.<br/> ![image](https://user-images.githubusercontent.com/112045530/194694364-976ca186-2c72-4b96-9997-414153e4b838.png)

> Interaction profiles: BlooXR support currently only supports BlooXR touch controller profile and Oculus touch controller profile.

### Select the target build platform

Android is the target build platform for BLOO XR apps and must be set as such before you can properly engage in app development. This enables the generation of an APK file after a build. Below are the steps to follow:
* Open the project in the Unity editor.
* From the top menu bar, select File > Build Settings.
* In the Build Settings window, select Android from the Platform list.
* When the button changes to build, the switch is successful and you can close the window.


### Define other settings

#### Controller configuration
* ‘BlooXR Support’ currently only supports adding the BlooXR touch controller profile and the Oculus touch controller profile in Interaction profiles. 
controller profile
* Controller development needs to use Action-based mode; input action needs to use XR Controller node. Configuration is similar to the following figure.
    > ![image](https://user-images.githubusercontent.com/112045530/194695031-75b729f3-4146-49f6-87f9-827b11f7738e.png)
* Input System needs to use the new version, set the path as follows.
    * project settings" -> "Player" -> "Active Input Handing" mode select "Input System Package(New)”
    > ![image](https://user-images.githubusercontent.com/112045530/194695066-6974a5ab-becb-4015-8ca1-77d5b1224c0e.png)

#### Build and System dependencies

1. You need to add the Kotlin dependencies as follows when you build the project.
* "project settings" -> "Player" -> "Build" option, check the box " Custom Main Gradle Template" option.
    > ![image](https://user-images.githubusercontent.com/112045530/194695197-d6716fdd-b95a-4a2b-8cce-6855b40df6a3.png)
* Open the "mainTemplate.gradle" file in the "Assets\Plugin\Android" directory of the project, and add the Kotlin dependencies to the "dependencies". 
    > ![image](https://user-images.githubusercontent.com/112045530/194695230-0474ffb1-a935-4bfe-a947-0e8021d85434.png)
    > ![image](https://user-images.githubusercontent.com/112045530/194695244-777fdeb5-cafb-4094-98c8-4f5284931047.png)

    > ```
    > dependencies {
    > implementation fileTree(dir: 'libs', include: ['*.jar'])
    > implementation 'org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.6.10'
    > **DEPS**}
    > ```

2. Set the minimum Android API level supported by the project.
* "project settings" -> "Player" -> "Minimum API Level" option is checked "Android 8.0 'Oreo' (API level 26)" option.
    > ![image](https://user-images.githubusercontent.com/112045530/194695707-0eeb2e3c-eb9b-47cf-93a4-b921913d8ec2.png)
* Set the Target API Level to Automatic (highest installed).

> Tips: After configuration, it is recommended to save and restart the project for development.

***
## Create the first OpenXR scene

### Sample Scenes (including controller sample)
You can download the OpenXR Plugin Samples (as follows) from Unity's package manager and get a quick overview of how to build the basic scene for VR.
> Controller Sample is a scene containing HMD and controller settings. 
![image](https://user-images.githubusercontent.com/112045530/194695999-63d4c3a1-2c5d-42f6-a7da-7caf559d60b5.png)

