Lets get started with CCS Sample Android for integrated CCS SDK in your Android code

##Register Application On CCS Portal Site
1. First step register your Application to CCS portal <https://ccs.bedigital.co.id/>.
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
Now that you have CCS SDK added on your Project, you can begin your configuration process. The first thing we’ll need to do is add some global settings. Open the AndroidManifest.xml file located at the root directory of your project. Let’s add some configuration options.

###1. Add Permision on your AndroidManifest.xml
```xml
<manifest ...>
	<uses-permission android:name="android.permission.INTERNET" />
</manifest>
```
By default CCS SDK already define the permission inside on SDK the list of pre defined permission are.

```xml
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
<uses-permission android:name="android.permission.CALL_PHONE" />
<uses-permission android:name="android.permission.USE_SIP" />
<uses-permission android:name="android.permission.CONFIGURE_SIP" />
<uses-permission android:name="android.permission.PROCESS_OUTGOING_CALLS" />
<uses-permission android:name="android.permission.VIBRATE" />
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.WRITE_SETTINGS" />
```
consider the pre defined SDK permission so you not add for multiple permission again on you project.

###2. Configure GCM on your project
CCS SDK need GCM push notification for initiate incoming call this is mandatory. Incoming call will not work if you ignore this step.
for configure GCM into yout project please refer to this official documentation https://developers.google.com/cloud-messaging/android/client
after you project already setup with GCM now you have GCM token ID for setup initation the CCS SDK.

###3. Configure CCS SDK
Create application Service extend to CCS ClientService SDK. But if you're already have a service class just extend to CCS ClientService and overide all following method.

```java
public class CCSAppService extends ClientService {

    @Override
    protected Configuration getConfiguration() {
        return null;
    }

    @Override
    protected void onCreateService() {

    }

    @Override
    protected void onStartCommandService(Intent intent, int i, int i1) {

    }

    @Override
    protected boolean onUnbindService(Intent intent) {
        return false;
    }

    @Override
    protected void onDestroyService() {

    }
}

```
Create Configuration
You can configure CCS SDK on this section the configurations like modified SIP transport and setup Partner Certificate Voice Call service is not enable by default. To enable voice call ```Configuration.enableVoice(true)``` must be set.

```java
@Override
protected Configuration getConfiguration() {
    Configuration configuration = new Configuration(this)
            //Replace certificate with your own certificate from CCS Developer Portal
            .certificate(getString(R.string.certificate))
            .enableVoice(true)
            .transport(Configuration.TRANSPORT_TLS);
    return configuration;
}
```
this code will return the following configuration are has setup.

Create service binder. This binder return the local application service that can be called on main activity
```java
@Override
protected IBinder getBinder() {
    return new ServiceBinder();
}

public class ServiceBinder extends Binder {
    public CCSAppService getService() {
        return CCSAppService.this;
    }
}
```
Add your Application service to AndroidManifest.xml
```xml
<service
    android:name=".CCSAppService"
    android:exported="true" />
```
That’s it for configuration. Next, let's learn about [Starting a Client](Starting-a-Client).