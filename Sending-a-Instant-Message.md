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

