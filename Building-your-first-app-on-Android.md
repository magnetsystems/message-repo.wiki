## Background
This Getting Started guide for Android will get you through how to build the Android Mobile app that will enable user-to-user chat within your Android app and across the platform to iOS users as well.  This will provide a step-by-step guide, complete with sample code.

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