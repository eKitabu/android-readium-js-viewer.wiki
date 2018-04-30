## Clone the github repositories
* `git clone --recursive -b ekitabu-develop https://github.com/eKitabu/android-readium-js-viewer.git`
* `git submodule update --init --recursive`

## Install Node.js

## Install Java 8 and Android Studio
Installation guide for Ubuntu: [link](https://askubuntu.com/questions/634082/how-to-install-android-studio-on-ubuntu)
<br/>
<br/>
**Important!** Use the following version of Android Studio: <br/>
https://dl.google.com/dl/android/studio/ide-zips/2.3.2.0/android-studio-ide-162.3934792-linux.zip

## Export your env variables
Open `.bashrc` and add the following:
* `export ANDROID_HOME=$HOME/Android/Sdk` -- this is where you installed Android Studio
* `export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/tools/bin:$ANDROID_HOME/platform-too`

## Install Android 6.0 / Android 7.0 via Android Studio

## Build the Chrome app
* `npm run prepare:all`
* `npm run chromeApp`

## Install `cca`
* `npm install -g cca`

To confirm the installation run `cca checkenv`.

## Add missing cordova plugins
Inside `cordova/eKitabu/` run the following commands:
* `cca plugin add cordova-plugin-device@1.1.7`
* `cca plugin add cordova-plugin-android-permissions@1.0.0`
* `cca plugin remove cordova-plugin-file`
* `cca plugin add cordova-plugin-file@4.3.3`

## Run the Android app on a connected device
* `cca run android --device`

# Development process
Please, refer to the [Developing the mobile app](https://github.com/eKitabu/android-readium-js-viewer/wiki/Developing-the-mobile-app) wiki page.