## Steps to install and build Android App

The App has been created with Ionic, so follow [these instructions](https://ionicframework.com/docs/intro/cli) first. After this:
```
> git clone https://github.com/nufke/ionic-loxberry-mqtt.git
> cd ionic-loxberry-mqtt
> npm install
> ionic build
> ionic capacitor build android --prod
```

After this, you can build the App in Android Studio.

**NOTE:** The App needs the [LoxBerry JWT Authentication Server](https://github.com/nufke/loxberry-jwt-auth-server) running on your LoxBerry.

## Known problems and solutions

Since Android 9.0 (API level 28), Google dropped support for unsecure network protocols in the Webview. This means access to non-HTTPS URLs will raise the ERR_CLEARTEXT_NOT_PERMITTED error. The recommended approach is to use HTTPS URLs from now on.

A workaround exists to enable unsecure HTTP connections. For this, add the following statement to the `application` section of the file `android/app/src/main/AndroidManifest.xml`, which has been created as part of the Ionic build flow:

```
android:usesCleartextTraffic="true"
```

After this, rebuild the App and deploy the APK to your mobile phone.