#Compiling zmNinja from Source

This wiki page is for folks who know what it takes to install Android and iOS SDKs. If you plan to build for iOS you need to have xCode installed along with its cli tools (and a mac). For Android, you need the SDKs installed.

Assuming you have a development environment set up, you need the following for zmNinja:

Step 1: Install NodeJS from `https://nodejs.org/download/`

Step 2: Install ionic and cordova

```bash
sudo npm install -g cordova
sudo npm install -g ionic
```

Now download zmNinja
`git clone https://github.com/pliablepixels/zmNinja`

Now add iOS and Android platforms (depending on what you are using)
```bash
cd ZmNinja
platform add ios
platform add  android
```

Also, if you are using android, please add crosswalk for better performance
```bash
ionic browser add crosswalk
```

And now run it in the Desktop first:
```bash
ionic serve -c 
```
(Note in desktop mode PTZ will not work)

The app should now load up in a browser

To compile a debug build for iOS:
```bash
ionic build ios
```
This does not produce an iOS ready ipa. What you need to do then is to open `platforms/ios/zmNinja.xcodeproj`
in Xcode. Then go to Project -> General, enable all these options as below and the compile and deploy on your device
![](http://www.pbase.com/arjunrc/image/160606356/medium.jpg)


To compile a debug build for Android:
```bash
ionic build android
```
If this complains of missing SDKs, you need to install the SDK version it requests
This should produce an APK file. To install it on your phone over adb, you'd do something like
```bash
adb install -r platforms/android/build/outputs/apk/android-armv7-debug.apk
```

