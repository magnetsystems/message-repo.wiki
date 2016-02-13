# Get Started

## Pre-requisites
#### iOS
1. Xcode 7+ and Cocoapods 0.39.0
2. Supports iOS 8 and above

#### Android
1. Android Studio 1.3+
2. Android JellyBean (API Level 16) and above

## Find Users to chat with

#### iOS
```
let searchQuery = "userName:*"
// Get all users with the tag "support"
// let searchQuery = "tags:support"

MMUser.searchUsers(searchQuery, limit: 100, offset: 0, sort: "userName:asc", success: {

}, failure: { error in

})
```

#### Android
```
String searchQuery = "userName:*"
// Get all users with the tag "support"
// String searchQuery = "tags:support"
User.search(searchQuery, 100, 0, "userName:asc", new ApiCallback<List<User>>() {
    @Override
    public void success(List<User> users) {

    }

    @Override
    public void failure(ApiError apiError) {

    }
});
```

## Create a Chat

#### iOS
```
let name = "myChat"
let subscribers = ... // Set of users you want to chat with

MMXChannel.createWithName(name, summary: "My private chat", isPublic: false, publishPermissions: .Subscribers, subscribers: subscribers, success: { channel in

}, failure: { error in

})
```

#### Android
```
String name = "myChat"
MMXChannel.create(name, "My private chat", false, MMXChannel.PublishPermission.SUBSCRIBER, users, new MMXChannel.OnFinishedListener<MMXChannel>() {
    @Override
    public void onSuccess(MMXChannel channel) {

    }

    @Override
    public void onFailure(MMXChannel.FailureCode failureCode, Throwable throwable) {

    }
});
```

## Send a Message (text, photos, location etc)

#### iOS
```
let content = ["message": "Hello Hackers!"]
// Create message
let message = MMXMessage(toChannel: myChat, messageContent: messageContent)

let awesomePhoto = MMAttachment(fileURL: imageURL, mimeType: "image/jpg")
message.addAttachment(awesomePhoto)

message.sendWithSuccess({ _ in

}, failure: { error in

})
```

#### Android
```
MMXMessage.Builder builder = new MMXMessage.Builder();
builder.channel(channel).content(content);
Attachment awesomePhoto = Attachment attachment = new Attachment(imageFile, "image/jpg");

builder.attachments(awesomePhoto);

channel.publish(message.getMmxMessage(), new MMXChannel.OnFinishedListener<String>() {
    @Override
    public void onSuccess(String s) {

    }

    @Override
    public void onFailure(MMXChannel.FailureCode failureCode, Throwable throwable) {

    }
});
```

## Recieve a Message

```
override func viewDidLoad() {
    super.viewDidLoad()

    // Register for a notification to receive the message
    NSNotificationCenter.defaultCenter().addObserver(
        self,
        selector: "didReceiveMessage:",
        name: MMXDidReceiveMessageNotification,
        object: nil)

    func didReceiveMessage(notification: NSNotification) {
        let userInfo : [NSObject : AnyObject] = notification.userInfo!
        //retrieve MMXMessage from userInfo
        let message = userInfo[MMXMessageKey] as! MMXMessage

        print("Received message with content: \(message.messageContent)")
    }


}
```

#### Android

```
MMX.EventListener eventListener =
new MMX.EventListener() {
  public boolean onMessageReceived(MMXMessage message) {

    // message.getContent() gives you the content

    return false;
  }
};
MMX.registerListener(eventListener);
// IMPORTANT: be sure to make the corresponding call to MMX.unregisterListener(eventListener) to prevent leaking the listener
```

## Get Chat history

#### iOS
```
let limit: Int32 = 10
let offset: Int32 = 0

let now = NSDate()
let anHourAgo = now.dateByAddingTimeInterval(-(60 * 60))
let ascending = false
myChat.messagesBetweenStartDate(anHourAgo, endDate: now, limit: limit, offset: offset, ascending: ascending, success: { totalCount, message in

}, failure: { error in

})
```

#### Android
````
int limit = 10;
int offset = 0;

Date now = new Date();
Date anHourAgo = new Date(now.getTime() - (60 * 60 * 1000l));
boolean ascending = false;
myChat.getMessages(anHourAgo, now, limit, offset, ascending, new MMXChannel.OnFinishedListener<ListResult<MMXMessage>>(){
    @Override
    public void onSuccess(ListResult<MMXMessage> messages) {

    }

    @Override
    public void onFailure(MMXChannel.FailureCode failureCode, Throwable throwable) {
    }
});
```

## List of Chats screen

#### iOS

```
let myChats = [chatWithJane, chatWithJohnAndJane]

MMXChannel.channelDetails(myChats, numberOfMessages: 1, numberOfSubcribers: 3, success: { channelDetails in

}, failure: { error in

})
```

#### Android
```
List<MMXChannel> myChats = ...;

MMXChannel.getChannelDetail(myChats,
                new ChannelDetailOptions.Builder().numOfMessages(100).numOfSubcribers(10).build(),
                new MMXChannel.OnFinishedListener<List<ChannelDetail>>() {
    @Override
    public void onSuccess(List<ChannelDetail> channelDetails) {

    }

    @Override
    public void onFailure(MMXChannel.FailureCode failureCode, Throwable throwable) {

    }
});
```

## Find existing Chats with the same set of users

#### iOS
```
let users = [jane, john]

MMXChannel.findChannelsBySubscribers(users, matchType: .EXACT_MATCH, success: { matchingChannels in

}, failure: { error in

})
```

#### Android
```
MMXChannel.findChannelsBySubscribers(new HashSet<>(users), ChannelMatchType.EXACT_MATCH, new MMXChannel.OnFinishedListener<ListResult<MMXChannel>>() {
    @Override
    public void onSuccess(ListResult<MMXChannel> mmxChannelListResult) {

    }

    @Override
    public void onFailure(MMXChannel.FailureCode failureCode, Throwable throwable) {

    }
});
```

## Register User

#### iOS
```
// Create a user object
let user = MMUser()

// Required
user.userName = "john.doe@magnet.com"
user.password = "magnet"

// Register the user
user.register({ _ in

}, failure: { error in
    // 409 = the user is already registered
    if error.code == 409 {
        // If a user is already already registered automatically login
    } else {
        print("[ERROR]: Failed to register: \(error.localizedDescription)")
    }
})
```

#### Android
```
User.register(new UserRegistrationInfo.Builder()
        .userName("jane.doe")
        .password("magnet")
        .build(), new ApiCallback<User>() {
  public void success(User user) {

  }

  public void failure(ApiError apiError) {
    if (apiError.getKind() == 409) {
        // If a user is already already registered automatically login
    } else {

    }
  }
});
```

## Login as a User

#### iOS
```
// Log in user with an NSURLCredential
let credential = NSURLCredential(user: userName, password: password, persistence: .None)

MMUser.login(credential, success: {
    // IMPORTANT: Indicate that you are ready to receive messages now!
    MMX.start()

}, failure: { error in

})
```

#### Android
```
String username = ...;
String password = ...;

User.login(username, password, false, new ApiCallback<Boolean>() {
  public void success(Boolean aBoolean) {
    // IMPORTANT: Indicate that you are ready to receive messages now!
    MMX.start();
  }

  public void failure(ApiError apiError) {

  }
});
```