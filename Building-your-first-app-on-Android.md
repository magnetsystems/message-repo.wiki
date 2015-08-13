## Background
This  guide for Android will get you through how to build a new Android Mobile app that will enable user-to-user chat within your Android app and across the platform to iOS users as well.

## Create a new App
Create a new App on the [Sandbox](https://sandbox.magneteng.com).

![Create new App](https://dl.dropboxusercontent.com/u/25131624/FriendsOfMagnet/CreateNewApp.png)

## Download configuration
Download ````myapp.properties```` and place it in your new Android Studio project under ````app/res/raw````

![Include myapp.properties in your new Xcode project](https://dl.dropboxusercontent.com/u/25131624/FriendsOfMagnet/IncludePropertiesInProject.png)

##  Initialize Magnet Message SDK
It is common to initialize the Magnet Message SDK during the creation of the Application as below.

````java
import com.magnet.mmx.client.api.MagnetMessage;

public void onCreate() {
    ...
    MagnetMessage.init(this, R.raw.myapp);  // myapp.properties configures Magnet Message endpoints
    MagnetMessage.startSession(null);
}
````

##  Register yourself as a User
To send a message as a user, you need to register yourself as a user in Magnet Message.

````java
String username = "jane.doe";
byte[] password = "magnet".getBytes();

MMXUser user = new MMXUser.Builder().username(username).build();
MMXUser.register(user, password, new MagnetMessage.OnFinishedListener<Boolean>() {
  @Override
  public void onSuccess(Boolean aBoolean) {

  }

  @Override
  public void onFailure(MagnetMessage.FailureCode failureCode, Exception e) {
  
  }

});
````
##  Login as that User
Once the user has been registered, we can now login as this registered user.

````java
String username = "jane.doe";
byte[] password = "magnet".getBytes();

MMXUser.login(username, password, new MagnetMessage.OnFinishedListener<Void>() {
  @Override
  public void onSuccess(Void aVoid) {

  }

  @Override
  public void onFailure(MagnetMessage.FailureCode failureCode, Exception e) {

  }
});
````

##  Get current user
After logging in, to get the current user, use the code below.

````java
MMXUser currentUser = MMXUser.getCurrentUser();
````

##  Get the users you want to send a message to
To get all users whose name starts with a ````J````, use the code below.

````java
MMXUser.FindResult usersResult = MMXUser.findByName("J", 20);
List<MMXUser> users = usersResult.users;
MMXUser johnDoe = users.get(0);
````

##  Create and send the message
Now we can create the message that we want to send, identify the recipients for the message and send the message.
````java
HashSet<MMXid> recipients = new HashSet<MMXid>();
recipients.add(new MMXid(johnDoe.getUsername()));

HashMap<String, Object> content = new HashMap<String, Object>();
content.put("foo", "bar");

// Build the message
MMXMessage message = new MMXMessage.Builder()
                .recipients(recipients)
                .content(content)
                .build();

String messageId = message.send(new MagnetMessage.OnFinishedListener<String>() {
  @Override
  public void onSuccess(String s) {

  }

  @Override
  public void onFailure(MagnetMessage.FailureCode failureCode, Exception e) {

  }

});
````
##  Receive the message
Now, to receive a message that is sent from another user, we define a listener to listen for incoming messages.
````java
MagnetMessage.OnMessageReceivedListener messageListener =
            new MagnetMessage.OnMessageReceivedListener() {
              public boolean onMessageReceived(MMXMessage message) {
                Log.d(TAG, "onMessageReceived(): " + message.getId());
                for (Map.Entry<String, Object> entry : message.getContent().entrySet()) {
                  //receivedContent.put(entry.getKey(), entry.getValue());
                }
                return false;
              }
            };
MagnetMessage.registerListener(messageListener);
````
##  Advanced:  Wakeup users
If a message is sent to a user who is registered, but not currently online, we provide the capability to provide a mechanism to notify the app that there is a pending incoming message.  This leverages the platform's push technology - in the case of Android: GCM.

### Configuration
To enable wakeup support through Google Cloud Messaging, you need to register an app in the [Google Developer Console](https://developers.google.com/mobile/add) and enable Cloud Messaging.  After enabling Cloud Messaging for your app, you should receive a **Server API Key** and a **Sender ID**.

Populate these values into the your app's **Settings** on the [Sandbox](https://sandbox.magneteng.com).

Download the properties file from Sandbox and place it in the app.  `<project dir>/app/src/main/res/raw/`.

### Updating the AndroidManifest.xml
Google Cloud Messaging has very specific requirements for AndroidManifest.xml.  Your app needs to:

1. Declare a new permission. `<permission>`
2. "Use" that permission. `<uses-permission>`
3. Protect GCM BroadcastReceiver with this permission
4. Set the appropriate Intent filter for these messages. 

````xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.magnet.demo.mmx.starter" >

    <permission
        android:name="com.magnet.demo.mmx.starter.permission.C2D_MESSAGE"
        android:protectionLevel="signature" />

    ...
    <uses-permission android:name="com.magnet.demo.mmx.starter.permission.C2D_MESSAGE" />

      ...
        <receiver
            android:name="com.magnet.mmx.client.MMXGcmBroadcastReceiver"
            android:permission="com.google.android.c2dm.permission.SEND" >
            <intent-filter>
                <action android:name="com.google.android.c2dm.intent.RECEIVE" />

                <category android:name="com.magnet.demo.mmx.starter" />
            </intent-filter>
        </receiver>
      ...
</manifest>
````
### Implement and register the MMXClient.MMXWakeupListener
It is up to you to decide how you should handle the wakeup.  An common implementation of the MMXWakeupListener is to just start the MagnetMessage session.:

````java
  public void onWakeupReceived(final Context applicationContext, Intent intent) {
    MagnetMessage.registerListener(new MagnetMessage.OnMessageReceivedListener() {
      public boolean onMessageReceived(MMXMessage mmxMessage) {
        //handle these messages.
        return false;
      }
    });
    MagnetMessage.startSession(null);
  }
````

And register your implementation with MMXClient:
````java
    // register a wakeup listener for GCM and/or timer in Application.onCreate()
    MMXClient.registerWakeupListener(this, MyWakeupListener.class);
````