The following article describes how to install and run the Android Device Monitor on a computer running Microsoft Windows. While not necessary for developers running Android Studio, this can be useful for gathering detailed diagnostic information for reporting production defects.

## Installing Java Development Kit

Before you attempt to install the Android SDK, you should install the Java Development Kit, which it depends on.

 * Visit http://www.oracle.com/technetwork/java/javase/downloads/index.html
 * Click the 'Download' button underneath the 'Java' icon
 * Click 'Accept License Agreement' radio button underneath version to download (Java SE Development Kit 8u101 at the time of writing)
 * Click the filename for your operating system to start the download (jdk-8u101-windows-x64.exe for 64-bit Windows)
 * Wait for the download to complete
 * Run the downloaded executable to start installing the JDK
 * Complete the installation wizard
  * The default options work fine for Java SE Development Kit 8u101 (no need to change values)
  * You do not need to complete 'Next Steps'

Once you have completed this, you can continue by installing the Android SDK.

## Installing Android SDK

Device Monitor is available as part of the standalone Android SDK. The following instructions explain how to install only the pieces you need for Device Monitor to work.

 * Visit https://developer.android.com/studio/index.html
 * You will *not* be downloading Android Studio, instead click link labeled 'Download Options'
 * Underneath 'Get just the command line tools' click the link for the Windows .exe (installer_r24.4.1-windows.exe at the time of writing)
 * Agree to the license agreement and click the Download button
 * Wait for the download to complete
 * Run the downloaded executable to start installing the Android SDK
 * Complete the installation wizard
  * Since you installed the JDK, the installer should automatically detect it
  * Select 'Install just for me'
  * Keep the default installation path (C:\Users\\[user]\AppData\Local\Android\android-sdk)
  * You can install shortcuts or not... the instructions will work either way
  * Click 'Install' 
  * Click 'Next'
  * Click 'Finish' with the 'Start SDK Manager' checked
 * Install Tools using 'Android SDK Manager'
  * Click 'Deselect All'
  * Expand the 'Tools' folder and select 'Android SDK Tools' and 'Android SDK Platform-tools'
  * Expand the 'Extras' folder and select 'Google USB Driver'
  * Click the button labeled 'Install 3 packages...'
  * Accept the license for all three packages by clicking 'Accept License' radio button
  * Click 'Install'
  * Wait for the installation to complete (this likely will take a while, SDK tools is large)
  
  
 
