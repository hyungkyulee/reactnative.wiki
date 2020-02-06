# Android App

## Prepare for release
### 1. Turn off logging and debugging
1) Go to `android/app/src/debug/AndroidManifest.xml` and set the `android:debuggable` attribute to false
    ``` xml
    :
    <application 
      android:usesCleartextTraffic="true" 
      android:debuggable="false"
      tools:targetApi="28" 
      tools:ignore="GoogleAppIndexingWarning"
    />
    :
    ```
2) Go to `android/app/src/main/AndroidManifest.xml` and set the `android:debuggable="false"` to false

### 2. Minimise the build file and complication of outcome 
Go to <android/app/build.gradle> and set the below two attributes to false
``` gradle
def enableSeparateBuildPerCPUArchitecture = true
/**
 * Run Proguard to shrink the Java bytecode in release builds.
 */
def enableProguardInReleaseBuilds = true

```

### 3. Building a self signed APK for Google Play
1) Open the project on Android Studio with the 'android' folder of the react-native app directory
2) in Android Studio, Go to Build > Generate signed bundle / APK
3) Select APK and click Next
4) Under Key store path click Create new
5) Choose a path like *[any personal path in your local build system]*/keystores/android.jks
6) Choose passwords for the keystore and key
7) Enter the certificate information (note: this won’t be displayed in the app, just the certificate)
8) if you get an error: `“Your app is using permissions that require a privacy policy”`, add the tag and permission code to the manifest element of the file: android/app/src/main/AndroidManifest.xml
``` xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
+  xmlns:tools="http://schemas.android.com/tools"
  package="com.navienapp">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO"/>
+   <uses-permission tools:node="remove" android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
:
```
> in order to avoid an error for CAMERA and RECORD_AUDIO permission, the privacy policy url on the 'store listing' should be set
9) Click OK and click Next. Select both the V1 and the V2 signature version and click Finish
10) A build will create an 'release' directory and both of apk files: `app-x86-release.apk` and `app-armeabi-v7a-release.apk` inside of the folder 'android/app/release'

## Release on Play Store
### 1. Setup 'Play Console'
in order to test the app with a group or a Google Play user
1) Create Google account (e.g. 'username@gmail.com')
2) Create Google Play Console with payment ($25)
3) Sign-in to 'Play Console'
4) select 'setting' -> 'Manage email lists' -> 'Create new list'
5) Type a name to identify your list of testers.
     > *Users need a Google Account (@gmail.com) or a Google Apps account to join a test.*
6) select 'create new list'

### 2. Release the app
in order to test the app with a group or a Google Play user
Create New App with the Title in https://play.google.com/apps/publish 
1) 'Store listing' : set-up with the below mandatory fields
    - Short/Full Description
    - Graphic Assets (Icon: 512 x 512)
    - Screenshots (two representative images: 320~3840px per any side)
    - Application Type
    - Category
    - Contact Detail (Email)
    - Privacy Policy
   Save Draft and then check any missing field to turn the check box on 'Store listing' menu to green 
2) 'App Release' : Select 'Manage' on 'Internal Test'-> 'Create Release' -> Continue -> Accept on the T&Cs -> Release Name -> upload all apk files from the 'android/app/release' -> save
3) 'Content Rating' : Continue -> Select 'Utility' -> tick all 'No' for the questionnaires to ask to include any harmful contents -> save -> calculating rating -> apply rating
4) 'Pricing & Distribution' : Select 'Free' option -> No Ads -> Select simply the all country availability option -> tick the 'marketing opt-out', 'content guideline', and 'US exports law' -> save
5) 'App content' : select '18+' target age -> check 'Your app doesn't appeal to children' -> Email address -> Submit to be reviewed by Google

> All completed shows 'Ready to publish' message on the App main dashboard

6) Select 'App' -> Go to 'App Release' menu again -> Review -> Roll out
7) Select the tester registered, and add more testers if necessarily.

