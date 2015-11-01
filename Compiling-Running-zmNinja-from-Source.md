#Compiling zmNinja from Source

## 1. Common steps - Desktop/Android/iOS

**Step 1:** install node.js

For Ubuntu:
```bash
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs
```

For other systems:
Just download [NodeJS](https://nodejs.org) and install it 

**Step 2:** install cordova and ionic
```bash
sudo npm install -g cordova ionic
```

**Step 3:** download zmNinja
```bash
git clone https://github.com/pliablepixels/zmNinja.git
```

**Step 4:** configure zmNinja and get all required plugins
```bash
cd zmNinja
sudo npm install
sudo npm install -g gulp
ionic state restore # this may take time, grab a coffee
```

Note that when you do ``ionic state restore`` it will all android and iOS directories too. You need to do this step even if you run it in desktop. 

##2. Making an iOS build
**Note:** You need to be doing this on a mac, with Xcode and the SDK installed
To compile a debug build for iOS:

```bash
ionic build ios
```
This does not produce an iOS ready ipa. What you need to do then is to open `platforms/ios/zmNinja.xcodeproj`
in Xcode. Then go to Project -> General, enable all these options as below and the compile and deploy on your device
![](http://www.pbase.com/arjunrc/image/160606356/medium.jpg). Make sure you use your provisioning profiles.

##3. Making an Android build
**Note:** You need to have the Android SDK and build tools installed
To compile a debug build for Android:

```bash
ionic build android
```

If this complains of missing SDKs, you need to install the SDK version it requests
This should produce an APK file. To install it on your phone over adb, you'd do something like

```bash
adb install -r platforms/android/build/outputs/apk/android-armv7-debug.apk
```

##3. Running it on a desktop
zmNinja can also run inside your browser as a desktop app. 

**Step 1**: Set up the proxy redirect

```bash
cp ionic.project.sample ionic.project
```
Now edit ionic.project and the in the line that says

```
"proxyUrl": "http://server/zm",
```
replace ``server`` with your ZM hostname or IP. Note that if you are using SSL its important that the hostname matches the common name you used when generating the certificate. For example, if you used a common name of my _server.ddns.net_ and then specified its IP here, SSL would fail.

What we are doing here is telling ionic to proxy requests to ZM via a proxy server - this is needed so that SSL as well as API authentication works. Plus this is needed to avoid CORS problems in desktops

**Step 2:** First run
For some odd reason, the app does not start unless you set up the initial config this way

```bash
ionic serve --lab
```
This will open a browser with zmNinja and two windows - one with a mock of iOS and one with Android. Fill in your auth credentials and hit save. Then exit.

**Step 3:** Subsequent runs
Simply do a (while inside the zmNinja root directory)

```bash
ionic serve 
-or-
ionic serve -c # to display console logs in the terminal - recommended to debug and figure out what's going wrong
``

And enjoy.
