CCS offers software development kits for Instant Message – the CSS SDKs – that you integrate with your smartphone or application for easily adding instant messaging based features.

The ```MessageClient``` is the entry point to Instant Messaging functionality in the CCS SDK.

###Setup a Messaging Client
Messages are sent through the ```MessageClient``` and events are received using the ```MessageListener```. The message client is owned by the ```CcsClientInt``` and accessed using ```CcsClientInt.getMessageClient()``` Instant messaging is not enabled by default. To enable instant messaging, ```Configuration.enableMessaging(true)``` must be set.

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
        String to = user_id;
        String text = "Hello word";

        /* Call SDK to send message */
        MessageChat message = new MessageChat(from, to, text);
        getService().getCcsClient().getMessageClient().send(message);
        /* ======================== */
}
```

###Message Listener
```MessageListener``` is a class to listen all message event. such as receive message, message status, message state change.

```java
class MyMessageListener implements MessageListener {
        @Override
        public void onReceiveMessage(Chat chat, MessageChat message) {
            
        }

        @Override
        public void onReceiveMessageStatus(Chat chat, MessageStatus message) {

        }

        @Override
        public void onReceiveMessageChatState(Chat chat, MessageChatState message) {

        }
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
```java
@Override
public void onReceiveMessageStatus(Chat chat, MessageStatus message) {
       //Update ui when receive message status here
}
```
Message status have four type which is:

1. ```MessageStatus.SEND``` indicate message has successfully send to server.
2. ```MessageStatus.DELIVERED``` indicate message has successfully send to destionation.
3. ```MessageStatus.SEEN``` indicate message has already seen or read by user.
4. ```MessageStatus.FAILURE``` indicate message has fail to send.

###Detect Connection Changed
When connection to server has loss or change, there is an event on the ```ConnectionChangedListener```, ```onConnectionChanged``` with connection state:

1. ```ConnectionState.connecting``` : The SDK will try connecting to server.
2. ```ConnectionState.connected``` : The SDK already connected to server.
3. ```ConnectionState.authorized``` : The account successfully authorized and ready to use.
4. ```ConnectionState.disconnected``` : The SDK has been disconnected from server.

###Message Chat State
When user are composing a message or user active or not, there is an event on the ```ConnectionChangedListener```, ```onReceiveMessageChatState``` with message chat state:

```java
@Override
public void onReceiveMessageChatState(Chat chat, MessageChatState message) {
      //Update ui when receive message status here
}
```

1. ```ChatState.composing``` : Indicated user is composing or typing a message.
2. ```ChatState.paused``` : Indicate user stop composing or typing a message.
3. ```ChatState.gone``` : Indicate user is gone or inactive.
4. ```ChatState.active``` : Indicate user is active or online.

