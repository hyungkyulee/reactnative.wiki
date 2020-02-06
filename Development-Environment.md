React Native is an open-source mobile application framework created by Facebook. It is used to develop applications for Android, iOS, Web and UWP by enabling developers to use React along with native platform capabilities. Furthermore, an incomplete port for Qt also exists.

https://facebook.github.io/react-native/ 

***

# Settings

## How to setup Android on MacOS
### 1. To use Homebrew
1) Install homebrew
   ```
   ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
   ```
2) Install adb and Starting adb
   ```
   brew cask install android-platform-tools
   adb devices
   ```

### 2. To install minimum SDK
1) Do the basic steps
   ```
   rm -rf ~/.android-sdk-macosx/
   cd ~/Downloads/
   unzip tools_r*-macosx.zip
   mkdir ~/.android-sdk-macosx
   mv tools/ ~/.android-sdk-macosx/tools
   ```

2) Run the SDK Manager
   ```
   sh ~/.android-sdk-macosx/tools/android
   ```

### 3. To install Android Studio (recommended)
  * Install the Android Studio at https://developer.android.com/studio
  * Add the following lines to the end of ~/.bashrc or ~/.zshrc
    
   ```
   export ANDROID_HOME=/Users/$USER/Library/Android/sdk
   export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
   ```

### 4. clean build
1) Clear the native build folders
   ```
   iOS: rm -rf ios/build
   Android: ./android/gradlew clean -p ./android/
   ```

2) delete watchman
   ```
   $ watchman watch-del-all
   ```

3) delete temporary files
   ```
   rm -rf $TMPDIR/react-*
   rm -rf $TMPDIR/npm-*
   rm -rf $TMPDIR/haste-*
   rm -rf $TMPDIR/metro-*
   rm -rf $TMPDIR/haste-map-react-native-packager-*
   ```

4) delete temporary files
   ```
   delete and reinstall node modules
   ```

5) delete and re-install CocoaPods, if any
   ```
   $ rm -rf ios/Pods
   $ cd ios
   $ pod cache clean --all
   ```

6) clean native build folders (as seen above)
   ```
   $ ./android/gradlew clean -p ./android/
   $ rm -rf ios/build
   ```

7) clean iOS simulator files, replace "appName" with your own
   ```
   $ rm -rf ~/Library/Developer/Xcode/DerivedData/appName-*
   ```

7) reset React Native cache
   ```
   $ npm start -- --reset-cache
   ```

***

# Build Tips