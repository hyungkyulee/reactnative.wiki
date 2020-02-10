React Native is an open-source mobile application framework created by Facebook. It is used to develop applications for Android, iOS, Web and UWP by enabling developers to use React along with native platform capabilities. Furthermore, an incomplete port for Qt also exists.

https://facebook.github.io/react-native/ 

***

# Installing dependencies

## Node, Python2, JDK
### on Windows
1) Install the 'chocolatey', a popular package manager for Windows
 - Simplify Complex Processes, Save Time & Effort
 - Write Once, Deploy Anywhere, with Anything, and then Simply Track & Manage
 * https://chocolatey.org/install

> Run Administrative PowerShell, and also ensure Get-ExecutionPolicy is not Restricted. If it returns 'Restricted', then run 'Set-ExecutionPolicy AllSigned'
```
PS C:\WINDOWS\system32> Get-ExecutionPolicy
Restricted
PS C:\WINDOWS\system32> Set-ExecutionPolicy AllSigned

Execution Policy Change
The execution policy helps protect you from scripts that you do not trust. Changing the execution policy might expose
you to the security risks described in the about_Execution_Policies help topic at
https:/go.microsoft.com/fwlink/?LinkID=135170. Do you want to change the execution policy?
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "N"): A
PS C:\WINDOWS\system32> Get-ExecutionPolicy
AllSigned
PS C:\WINDOWS\system32> Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
Getting latest version of the Chocolatey package for download.
Getting Chocolatey from https://chocolatey.org/api/v2/package/chocolatey/0.10.15.
Downloading 7-Zip commandline tool prior to extraction.
Extracting C:\Users\hyungkyu.lee\AppData\Local\Temp\chocolatey\chocInstall\chocolatey.zip to C:\Users\hyungkyu.lee\AppData\Local\Temp\chocolatey\chocInstall...
Installing chocolatey on this machine
Creating ChocolateyInstall as an environment variable (targeting 'Machine')
  Setting ChocolateyInstall to 'C:\ProgramData\chocolatey'
WARNING: It's very likely you will need to close and reopen your shell
  before you can use choco.
Restricting write permissions to Administrators
We are setting up the Chocolatey package repository.
The packages themselves go to 'C:\ProgramData\chocolatey\lib'
  (i.e. C:\ProgramData\chocolatey\lib\yourPackageName).
A shim file for the command line goes to 'C:\ProgramData\chocolatey\bin'
  and points to an executable in 'C:\ProgramData\chocolatey\lib\yourPackageName'.

Creating Chocolatey folders if they do not already exist.

WARNING: You can safely ignore errors related to missing log files when
  upgrading from a version of Chocolatey less than 0.9.9.
  'Batch file could not be found' is also safe to ignore.
  'The system cannot find the file specified' - also safe.
chocolatey.nupkg file not installed in lib.
 Attempting to locate it from bootstrapper.
PATH environment variable does not have C:\ProgramData\chocolatey\bin in it. Adding...
WARNING: Not setting tab completion: Profile file does not exist at
'C:\Users\hyungkyu.lee\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1'.
Chocolatey (choco.exe) is now ready.
You can call choco from anywhere, command line or powershell by typing choco.
Run choco /? for a list of functions.
You may need to shut down and restart powershell and/or consoles
 first prior to using choco.
Ensuring chocolatey commands are on the path
Ensuring chocolatey.nupkg is in the lib folder
```

2) check if choco is correctly installed. 
```
PS C:\WINDOWS\system32> choco
Chocolatey v0.10.15
Please run 'choco -?' or 'choco <command> -?' for help menu.
```

3) Install packages

> Open an Administrator Command Prompt (right click Command Prompt and select "Run as Administrator"), then run the following command:
```
choco install -y nodejs.install python2 jdk8
```

4) check the version of node(8.3+) and java(1.8.0+)
```
PS C:\WINDOWS\system32> java -version
java version "1.8.0_211"
Java(TM) SE Runtime Environment (build 1.8.0_211-b12)
Java HotSpot(TM) 64-Bit Server VM (build 25.211-b12, mixed mode)
PS C:\WINDOWS\system32> node -v
v13.7.0
PS C:\WINDOWS\system32> npm -v
6.13.6
```

## Android development environment
### on Windows

1) Install Android Studio
```
https://developer.android.com/studio/index.html
```
> Choose a "Custom" setup when prompted to select an installation type. Make sure the boxes next to all of the following are checked: Android SDK, Android SDK Platform, Performance (Intel ® HAXM) (See here for AMD), Android Virtual Device

2) Install the Android SDK
Android Studio installs the latest Android SDK by default. Building a React Native app with native code, however, requires the Android 9 (Pie) SDK in particular. Additional Android SDKs can be installed through the SDK Manager in Android Studio.

Appearance & Behavior → System Settings → Android SDK → "SDK Platforms" tab
Look for and expand the Android 9 (Pie) entry
```
Android SDK Platform 28
Intel x86 Atom_64 System Image or Google APIs Intel x86 Atom System Image
```
"SDK Tools" tab
```
expand the "Android SDK Build-Tools" entry, then make sure that 28.0.3 is selected.
```

3) Configure the ANDROID_HOME environment variable

Open the System pane under System and Security in the Windows Control Panel, then click on Change settings.... Open the Advanced tab and click on Environment Variables.... Click on New... 
```
ANDROID_HOME
c:\Users\YOUR_USERNAME\AppData\Local\Android\Sdk
```
> You can find the actual location of the SDK in the Android Studio "Preferences" dialog, under Appearance & Behavior → System Settings → Android SDK.

4) Add platform-tools to Path
Open the System pane under System and Security in the Windows Control Panel, then click on Change settings.... Open the Advanced tab and click on Environment Variables.... Select the Path variable, then click Edit. Click New and add the path to platform-tools to the list.
```
c:\Users\YOUR_USERNAME\AppData\Local\Android\Sdk\platform-tools
```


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