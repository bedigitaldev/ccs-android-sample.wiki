Before making a call please ensure the CCS already started. You can start CCS service with writing some awesome code.
at this stage, we expect you already completed the following : 

1. CCS UserID and Password (refer to Partner Registration portal document)
2. CCSAppService already started

###Start Client
```java
private void startClient() {
        SharedPreferences sharedPreferences = PreferenceManager.getDefaultSharedPreferences(this);
        String username = userTxt.getText().toString();
        String password = passwordTxt.getText().toString();
        String gcm_token = sharedPreferences.getString(QuickstartPreferences.REGISTRATION_ID, "");
        if (!getService().isCcsClientStarted()) {
            showSpinner();
            getService().startCcsClient(username, password, gcm_token, this);
        }
    }
```
* **username** : Username that you get from CCS Developer Portal
* **password** : Password that you get from CCS Developer Portal
* **gcm_token** : GCM registration token

Call this function to start the client
```java
 getService().startCcsClient(username, password, gcm_token, callback);
``` 
Callbacks
```java
class MyCallBack implements CallbackResults {
        @Override
        public void onFailed(ErrorType errorType) {
            //if failed start client
            //show what ever
        }

        @Override
        public void onSuccess() {
            //if success start client 
            //open main activity on this section
        }
    }
```

That’s it for starting a client. Next, let's learn about [Make and Receive Call](Make-and-Receive-Call).