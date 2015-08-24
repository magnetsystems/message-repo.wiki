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
import com.magnet.mmx.client.api.MMX;

public void onCreate() {
    ...
    MMX.init(this, R.raw.myapp);  // myapp.properties configures Magnet Message endpoints
}
````

##  Register yourself as a User
To send a message as a user, you need to register yourself as a user in Magnet Message.

````java
String username = "jane.doe";
byte[] password = "magnet".getBytes();

MMXUser user = new MMXUser.Builder().username(username).build();
user.register(password, new MMXUser.OnFinishedListener<Void>() {
  public void onSuccess(Void aVoid) {
    //Successful registration.  login?
    ...
  }

  public void onFailure(MMXUser.FailureCode failureCode, Throwable throwable) {
    if (MMXUser.FailureCode.REGISTRATION_INVALID_USERNAME.equals(failureCode)) {
      //handle a registration failure
      ...
      break;
    } else if (MMXUser.FailureCode.REGISTRATION_USER_ALREADY_EXISTS.equals(failureCode)) {
      //handle a registration failure
      ...
    } else {
      //show an error
      Log.e(TAG, "register() error: " + failureCode, throwable);
      Toast.makeText(LoginActivity.this,
              "Oops.  Please try again.", Toast.LENGTH_LONG).show();
    }
  }
});
````
##  Login as that User
Once the user has been registered, we can now login as this registered user.

````java
String username = "jane.doe";
byte[] password = "magnet".getBytes();

MMX.login(username, password, new MMX.OnFinishedListener<Void>() {
  public void onSuccess(Void aVoid) {
    //success!
    //if an EventListener has already been registered, start receiving messages
    MMX.enableIncomingMessages(true);
  }

  public void onFailure(MMX.FailureCode failureCode, Throwable throwable) {
    if (MMX.FailureCode.SERVER_AUTH_FAILED.equals(failureCode)) {
        //login failed, probably an incorrect password
        ...
    } else {
      Log.e(TAG, "loginHelper() error: " + failureCode, throwable);
      Toast.makeText(LoginActivity.this,
              "Oops.  Please try again.", Toast.LENGTH_LONG).show();
    }
  }
});
````

##  Get current user
After logging in, to get the current user, use the code below.

````java
//getCurrentUser() will return null if not currently logged in
MMXUser currentUser = MMX.getCurrentUser();
````

##  Get the users you want to send a message to
To get all users whose name starts with a ````J````, use the code below.

````java
MMXUser.FindResult usersResult = MMXUser.findByName("J", 20, new MMXUser.OnFinishedListener<ListResult<MMXUser>>() {
  public void onSuccess(ListResult<MMXUser> users) {
    if (users.totalCount > 0) {
      MMXUser johnDoe = users.items.get(0);
      ...
    }
  }

  public void onFailure(MMXUser.FailureCode failureCode, Throwable throwable) {

  }
});
````

##  Create and send the message
Now we can create the message that we want to send, identify the recipients for the message and send the message.
````java
HashSet<MMXUser> recipients = new HashSet<MMXUser>();
recipients.add(johnDoe);

HashMap<String, String> content = new HashMap<String, String>();
content.put("foo", "bar");

// Build the message
MMXMessage message = new MMXMessage.Builder()
                .recipients(recipients)
                .content(content)
                .build();

String messageId = message.send(new MMXMessage.OnFinishedListener<String>() {
  public void onSuccess(String id) {
    //success
    
  }

  public void onFailure(MMXMessage.FailureCode failureCode, Throwable throwable) {

  }
});
````
##  Receive the message
Now, to receive a message that is sent from another user, we define a listener to listen for incoming messages.
````java
MMX.EventListener eventListener =
            new MMX.OnMessageReceivedListener() {
              public boolean onMessageReceived(MMXMessage message) {
                Log.d(TAG, "onMessageReceived(): " + message.getId());
                for (Map.Entry<String, Object> entry : message.getContent().entrySet()) {
                  //receivedContent.put(entry.getKey(), entry.getValue());
                }
                return false;
              }
            };
MMX.registerListener(eventListener);
//be sure to make the corresponding call to MMX.unregisterListener(eventListener) to prevent leaking the listener
````
## Delivery confirmations
Upon receiving a message, the receiver can acknowledge the message.
````java
receivedMessage.acknowledge(new MMXMessage.OnFinishedListener<Void>() {
  public void onSuccess(Void aVoid) {
    //success!
  }

  public void onFailure(MMXMessage.FailureCode failureCode, Throwable throwable) {
    Log.e(TAG, "Exception: " + failureCode, throwable);
  }
};
````

The sender will get the acknowledgement through the EventListener.
````java
MMX.EventListener messageListener = new MMX.EventListener() {
  public boolean onMessageReceived(MMXMessage message) {
    return false;
  }

  public boolean onMessageAcknowledgementReceived(MMXUser from, String messageId) {
    //handle the acknowledgement
    return false;
  }
};
MMX.registerListener(messageListener);
````

## Handling disconnection
Occasionally MMX may get logged out and will disconnect.  To handle this scenario, override the method on the EventListener.
````java
MMX.EventListener messageListener = new MMX.EventListener() {
  public boolean onMessageReceived(MMXMessage message) {
    return false;
  }

  public boolean onLoginRequired(MMX.LoginReason reason) {
    MMX.login(...);
    return false;
  }
};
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
### Implement and register an intent to broadcast MMX.registerWakeupBroadcast()
When an MMX wakeup event occurs, the MMX SDK will broadcast the Intent registered with MMX.registerWakeupBroadcast().  It is up to you to decide what to do with this intent.  An common implementation is to implement a BroadcastReceiver that starts the MMX session in the onReceive():

````java
  public class MyBroadcastReceiver extends BroadcastReceiver {
    public void onReceive(Context context, Intent intent) {
      Log.d(TAG, "onReceive(): received intent: " + intent);
      MMX.registerListener(new MMX.EventListener() {
        public boolean onMessageReceived(MMXMessage mmxMessage) {
          //handle these messages.
          return false;
        }
      });
      MMX.login(...);
    }
  }
````

Ensure you declare this receiver in the AndroidManifest.xml:
````java
        <receiver android:name=".MyBroadcastReceiver" android:exported="false">
            <intent-filter>
                <action android:name="com.mypackage.myapp.MY_ACTION" />
            </intent-filter>
        </receiver>
````

And register your intent with MMX:
````java
    Intent intent = new Intent("com.mypackage.myapp.MY_ACTION");
    MMX.registerWakeupBroadcast(intent);
````