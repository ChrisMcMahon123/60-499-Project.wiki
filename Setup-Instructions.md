Android Requirements
- Android SDK - Android Studio 
  https://developer.android.com/studio/

- Android NDK - Revision 17c
  https://developer.android.com/ndk/downloads/older_releases

- Note: DO NOT INSTALL THE NDK THROUGH ANDROID STUDIO
- Java 1.8

Windows Install

Use this site as a reference as well

1) Download the VPlay SDK from https://v-play.net/
    - Need to create an account and sign in

2) Install the Qt Creator and Qt Framework

3) Run 'MaintenanceTool' and select 'install additional packages'
   - Found in the install directory 'V-PlaySDK'
   - Select the Qt Windows versions in order to build for the Windows Desktop
   - Select the Qt Android versions to build for Android devices
   - Download size is approx 10gbs

![Windows Install](https://github.com/ChrisMcMahon123/60-499-Project/blob/master/Documentation/Windows%20Install.PNG)

   Note: We are using the MinGW compiler, the MSVC ones are NOT necessary!
 
4) Finish the installation

5) When launching Qt Creator, go to 'Tools' then 'Options'
    - In options, go to 'Devices'
    - Properly set the directories for the Android SDK and NDK. The java version should be correctly selected already
    - Once finished, restart Qt Creator

![Android Setup](https://github.com/ChrisMcMahon123/60-499-Project/blob/master/Documentation/Android%20Setup.PNG)

6) Upon restarting, go back to 'Tools', 'Options' then 'Kits'
    - Should see Android kits and Windows kits

7) When creating new projects or existing project, should be able to select those kits
   - make sure the MinGW kit is selected to properly run the application on the windows desktop
