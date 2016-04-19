###Setup an App to App Call
Use the CallClient to start the call (onnet or offnet), pass the number of callee (destination party) to the call method.
To start an onnet call (app to app call) please use the following code: 

for App to App call use **user_id** for calling
```java
CallClient call = getService().getCallClient(MainActivity.this).onnetCall(user_id, new MyCallListener());
```
###Setup an App to Phone Call
CCS SDK enable the user for calling to Legacy phone number such as Mobile or PSTN MDN. Please use this endpoint API accordingly. App to Phone Call service is not open by default, please call our Sales team to acquire this service.

for App to Phone use **phone number** for calling
```java
CallClient call = getService().getCallClient(MainActivity.this).offnetCall("+622190001234", new MyCallListener());
```

###Click to Call
This API is designed to enable anonymous user (without registration) for making call to call center. Username and password are predefined and given to partner after requesting this service. The Destination number also predefined and hardcoded in the application. One dialed number is assigned for each call button. **Contact us if you need this service**.

```java
getService().getCcsClient().startClickToCall(this, username, password, gcm_token, number, new OnCallListener() {
    @Override
    public void onCallStarted() {
        //Open Call Screen Activity
        Intent intent = new Intent(LoginActivity.this, OutgoingCallScreenActivity.class);
        startActivity(intent);
    }

    @Override
    public void onCallFailed(ErrorType errorType) {
        //Show Error Message
        Toast.makeText(LoginActivity.this, errorType.getDescription(), Toast.LENGTH_LONG).show();
    }
});
```

Before call the functions make sure you create call listener to listen the call process
Call Listener
```java
private class MyCallListener implements OnCallListener {
    @Override
    public void onCallStarted() {
        Intent intent = new Intent(MainActivity.this, OutgoingCallScreenActivity.class);
        startActivity(intent);
    }
}
```
onCallStarted listener will be notified once the call has been succeeded, next you can open call screen activity.

###Outgoing Call Screen Activity
Create call screen activity implement OnCallStateListener override all implement method

```java
class MyCallStateListener implements OnCallStateListener {
        @Override
        public void onCallEnded(CallSession calls) {
            
        }

        @Override
        public void onCallEstablished(CallSession calls) {

        }

        @Override
        public void onCallProgressing(CallSession calls) {

        }

        @Override
        public void onHold(boolean isHold) {

        }
    }
```

**OnCallEstablished()** indicate call is connected and established on this method you can add timer to start call time and display call session
```java
@Override
public void onCallEstablished(final CallSession callSession) {
    runOnUiThread(new Runnable() {
        @Override
        public void run() {
            //Display call status and start call timer
            textView.setText(callSession.getLastReason());
            chronometer.setBase(SystemClock.elapsedRealtime());
            chronometer.start();
        }
    });
}
```
**OnCallProgressing()** indicate call on progress this return with call session parameter to display call session status
```java
@Override
public void onCallProgressing(final CallSession callSession) {
    runOnUiThread(new Runnable() {
        @Override
        public void run() {
            textView.setText(callSession.getLastReason());
            displayName.setText(callSession.getDisplayName());
        }
    });
}
```
**OnCallEnded()** indicate call already end and finished you can dismiss call screen activity on this function or display call status
```java
@Override
public void onCallEnded(final CallSession callSession) {
    Log.d(TAG, callSession.toString());
    runOnUiThread(new Runnable() {
        @Override
        public void run() {
            textView.setText(callSession.getLastReason());
            chronometer.stop();
            finish();
        }
    });
}
```
###Call Function

1. HangUp Call
To end call or hangup call call API endpoint _callClient.hangUp();_

2. Set Speaker On/Off
To set speaker on/off call API endpont _callClient.setSpeaker(boolean on);_

3. Set Mute Call
To set mute call on/off call API endpoint _callClient.muteCall(boolean on);_

###Incoming Call Screen Activity
Create incoming call screen same as outgoing call screen class, this activity intent call by intent filter defined in app manifest if not defined so it’s will not work if incoming call initiated. Please see snippet below.

```xml
<activity
    android:name=".IncomingCallScreenActivity"
    android:allowTaskReparenting="true"
    android:excludeFromRecents="true"
    android:exported="true"
    android:launchMode="singleTask"
    android:screenOrientation="portrait">
    <intent-filter android:priority="10">
        <action android:name="com.android.ccssample.INCALL" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>
```
If any invite incoming call initiated it will call intent filter from manifest to open IncomingCallScreen activity.

That’s it for making a call. Next, let's learn about [Sending a Instant Message](Sending-a-Instant-Message).