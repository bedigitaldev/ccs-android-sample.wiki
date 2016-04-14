Lets get started with CCS Sample Android for integrated CCS SDK in your Android code

##Register Application On CCS Portal Site
1. First step register your Application to CCS portal <https://ccs.bedidigital.co.id/>.
2. Setup Application using certificate from CCS Developer Account

If you're using Android Studio:

1. If you haven't done so already, create an Android Project
2. Setup Grandle build with CCS library

##Installing with Gradle

Modify your build.gradle to include:

    repositories {
        maven { url  "http://dl.bintray.com/bedigitaldev/maven" }
    }
    
    compile 'com.bedigital:ccs-android-client-sdk:x.x.x'

replace x.x.x with latest build vesion number. example 1.0.1
Sycn and build Gradle for download the Library dependency

## Configuring Your Project
Now that you have CCS SDK added on yout Project, you can begin your configuration process. The first thing we’ll need to do is add some global settings. Open the AndroidManifest.xml file located at the root directory of your project. Let’s add some configuration options.

###1. Configure GCM on your project
CCS SDK need GCM push notification for initiate incoming call this is mandatory incoming call will not work if you ignore this step.
for configure GCM into yout project please refer to this official documentation https://developers.google.com/cloud-messaging/android/client
after you project already setup with GCM now you have GCM token ID for setup initation the CCS SDK.

###2. Configure CCS SDK
