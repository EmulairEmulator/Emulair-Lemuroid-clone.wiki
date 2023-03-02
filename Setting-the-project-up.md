### Installing Android Studio
This project is being worked on using Android Studio. Unfortunately, other IDEs aren't as powerful and useful for those kind of projects, so you will have to download it. To install Android Studio, go to https://developer.android.com/studio, click "Download", and follow all the necessary steps.

### Cloning the repo
To clone the repository on your PC, it is recommended to use Git (https://git-scm.com/downloads), but you can also just click on "Download ZIP" directly from the web version of GitHub.

### Building Emulair
Once the project has been opened, Android Studio will automatically download all necessary libraries and sync all the build.gradle files with the project. In case syncing fails or is interrupted, click on the "Sync project with Gradle files" button located at the right section of the top toolbar (the one that looks like a miniature elephant, the logo of Gradle). To build the project, simply click on the green hammer shaped button, located on the same toolbar. If anything fails, check if all the files are in place and if you are using the latest version of Android Studio.

### Choosing what version to run
Emulair has four flavours, two related to the cores (bundled or downloaded), and the other two related to what sources the app is downloaded from (Google Play or other sources). There is also a distinction to be made between "Debug" and "Release" - the debug version has different colours and a different name ("Emulair D" instead of simply "Emulair"). For testing purposes, it is recommended to choose the debug version, along with the "bundled" and "gplay" flavours (even if the app is not actually download from Google Play, it's good practice to choose "gplay" so you can test wether or not the Google Play exclusive features are working properly).

### Running Emulair on Android Studio's built-in emulator
To run Emulair directly from Android Studio, you need to set up a virtual Android device in the "Device Manager" section. Upon completing the setup, simply select your virtual device from the top toolbar's dropdown menu, the click the green arrow button on the right to run the app.

### Running Emulair on your mobile device
To run Emulair directly on your Android device, you'll first have to enable USB Debugging from your phone's settings, then select your physical device from the same dropdown menu mentioned above. Of course, the last step is to click the green "Run" button.