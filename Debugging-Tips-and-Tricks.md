# Debugging Tips and Tricks

## Expo Tools (pre-prod/test version of apps)

Please see this article to get started: https://docs.expo.dev/debugging/tools/.

## Production Debugging

At times, a bug may only present itself during production or development builds. Here's one way:

### Android APK Debugger

**Prerequisites**: Android Studio with an Emulator; A broken [APK](https://github.com/bluecolab/BlueColab_MobileDataViz/wiki/Frontend-Build-and-Deployment#building-an-android-dev-build-apk).

1. Please see [this article](https://developer.android.com/studio/debug/apk-debugger) to get started. Open the .apk file.
2. Wait for the analysis to finish.
3. Press the Play/Run button at the top.
   <img alt="image" src="https://github.com/user-attachments/assets/44ff4a3e-a998-443b-b77b-75bba61fd2b2" />
4. Wait for app to load in the emulator. If an error saying the app is already installed, allow the new version to be installed.
5. Open the logcat logs (see red arrow). You may need to lower the dropdown and select the active device if the console is blank.
   <img  alt="image" src="https://github.com/user-attachments/assets/c6362137-caf0-4396-a5c2-497ef3328c82" />
6. You can clear the logs by right clicking anywhere in the log window and hit 'Clear logs'.
   <img alt="image" src="https://github.com/user-attachments/assets/ec58d813-24a2-4344-9fc3-da764bf238d1" />
7. Test the app. The error logs there may tell you why crashes happen.
8. If you want to download the full logs, hit 'Export Logs to a File'. Download to desired location. If you don't see the option make the error logs window bigger.
   <img alt="image" src="https://github.com/user-attachments/assets/4ec835c8-a942-4f2a-9bb8-fdc6968a3f24" />
