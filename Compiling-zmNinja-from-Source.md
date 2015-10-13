#Compiling zmNinja from Source

This wiki page is for folks who know what it takes to install Android and iOS SDKs. If you plan to build for iOS you need to have xCode installed along with its cli tools (and a mac). For Android, you need the SDKs installed.

Note that zmNinja won't run on the desktop - it uses various plugins that are only available on devices.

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
npm install uglify-js clean-css ng-annotate gulp gulp-util bower gulp-concat gulp-sass gulp-minify-css gulp-rename shelljs jshint
ionic platform add iOS
ionic platform add  android
```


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

Note: If you are running Android <4.4 you MUST use cross-walk as your browser in the project. Android packaged a low performance web view that was rectified starting 4.4,so for prior versions, make sure you do ``ionic browser add crosswalk``

If this complains of missing SDKs, you need to install the SDK version it requests
This should produce an APK file. To install it on your phone over adb, you'd do something like
```bash
adb install -r platforms/android/build/outputs/apk/android-armv7-debug.apk
```