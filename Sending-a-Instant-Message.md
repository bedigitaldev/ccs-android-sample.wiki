CCS offers software development kits for Instant Message – the CSS SDKs – that you integrate with your smartphone or application for easily adding instant messaging based features.

The MessageClient is the entry point to Instant Messaging functionality in the CCS SDK.

###Setup a Messaging Client
Messages are sent through the MessageClient and events are received using the MessageListener. The message client is owned by the CcsClientInt and accessed using ```CcsClientInt.getMessageClient()``` Instant messaging is not enabled by default. To enable instant messaging, ```Configuration.enableMessaging(true)``` must be set.

```java
@Override
protected Configuration getConfiguration() {
        Configuration configuration = new Configuration(this)
                .certificate(getString(R.string.certificate))
                .enableMessaging(true)
                .transport(Configuration.TRANSPORT_TLS);
        return configuration;
}
```

###Sending a Message

```java
private void send(){
        String from = getService().getCcsClient().getConfiguration().getUserId();
        String to = user;
        String text = "Hello word";

        /* Call SDK to send message */
        MessageChat message = new MessageChat(from, to, text);
        getService().getCcsClient().getMessageClient().send(message);
        /* ======================== */
}
```

###Receive a Message.
Incoming messages ```MessageChat``` are delivered using the method ```onReceiveMessage``` on the ```MessageListener```.

```java
@Override
public void onReceiveMessage(Chat chat, MessageChat message){
        String user = chat.getUser();
        String text = message.getText().toString();
        String time = message.getTime().toString();

        /* Send seen message to sender */
        String from = getService().getCcsClient().getConfiguration().getUserId();
        MessageSeen messageSeen = new MessageSeen(item.getMessageID(), from, user);
        ccsClient.getMessageClient().send(messageSeen);
        item.setSeen(true);
}
```

###Message Status
When a message to a recipient is successfully sent, there is an event on the ```MessageListener```, ```onReceiveMessageStatus```.
Message status have four type which is:

1. ```MessageStatus.SEND``` indicate message has successfully send to server.
2. ```MessageStatus.DELIVERED``` indicate message has successfully send to destionation.
3. ```MessageStatus.SEEN``` indicate message has already seen or read by user.
4. ```MessageStatus.FAILURE``` indicate message has fail to send.

###Detect Connection Changed
When connection to server has loss or change, there is an event on the ```ConnectionChangedListener```, ```onConnectionChanged``` with connection state:

1. Connecting : The SDK will try connecting to server.
2. Connected : The SDK already connected to server.
3. Authorized : The account successfully authorized and ready to use.
4. Disconnected : The SDK has been disconnected from server.
