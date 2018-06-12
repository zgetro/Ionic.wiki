

Build Package

- ionic package build android


Add Platforms

-ionic cordova platform add android
-ionic cordova platform add ios

Cordova installation

-npm install -g cordova ionic

buit apk in output folder

- ionic cordova build android --release

Licence issue 

- mkdir "$ANDROID_HOME/licenses"
- echo -e "\n8933bad161af4178b1185d1a37fbf41ea5269c55" > "$ANDROID_HOME/licenses/android-sdk-license"

List Device 

~ adb devices
~ adb kill-server
~ adb start-server
~ adb devices

Run app on Device

- ionic cordova run android


Genereate Pages 

- ionic generate [<type>] [<name>] 


Cannot find module 'ionic-native' - Error
- npm install ionic-native --save



execution permission issue ionic v1
- chmod +x hooks/after_prepare/010_add_platform_class.js

change Environment

- rm -rf node_modules
- npm install

For Error Firebase

-npm install --save ng2-firebase

open android sdk manager

/opt/android-sdk-linux$ cd tools/./android