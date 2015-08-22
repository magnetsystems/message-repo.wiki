## Background
This guide for iOS will get you through how to build a new iOS Mobile app that will enable user-to-user chat within your iOS app and across the platform to Android users as well.

## Create a new App
Create a new App on the [Sandbox](https://sandbox.magneteng.com).

![Create new App](https://dl.dropboxusercontent.com/u/25131624/FriendsOfMagnet/CreateNewApp.png)

## Download configuration
Download ````Configurations.plist```` and include in it in your new Xcode project.

![Include Configurations.plist in your new Xcode project](https://dl.dropboxusercontent.com/u/25131624/FriendsOfMagnet/IncludePlistInProject.png)

## Installation with CocoaPods

[CocoaPods](http://cocoapods.org) is a dependency manager for Objective-C, which automates and simplifies the process of using 3rd-party libraries like Magnet Message in your projects. See the ["Getting Started" guide for more information](https://cocoapods.org).

### Podfile

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'

pod 'MMX', :git => 'https://github.com/magnetsystems/message-ios.git', :branch => 'api_simplification'
```

##  Initialize Magnet Message SDK
Initialize Magnet Message using the code below.
````objective-c
// In your AppDelegate
#import <MMX/MMX.h>

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Initialize Magnet Message
    [MMX setupWithConfiguration:@"default"];
    // Your code ...
}

@end

````

##  Register yourself as a User
````objective-c
NSString *username = @"jane.doe";
NSString *password = @"magnet";

NSURLCredential *credential = [NSURLCredential credentialWithUser:username password:password persistence:NSURLCredentialPersistenceNone];

MMXUser *user = [[MMXUser alloc] init];
user.displayName = @"Jane Doe";
[user registerWithCredential:credential success:^{

} failure:^(NSError *error) {
    // error.code == 409 if the user already exists
}];


````

##  Login as that User
````objective-c
NSString *username = @"jane.doe";
NSString *password = @"magnet";

NSURLCredential *credential = [NSURLCredential credentialWithUser:username password:password persistence:NSURLCredentialPersistenceNone];
            
[MMXUser logInWithCredential:credential success:^(MMXUser *user) {

} failure:^(NSError *error) {

}];

````

##  Get current user
After logging in, to get the current user, use the code below.

````objective-c
MMXUser *currentUser = [MMXUser currentUser];
````

##  Get the users you want to send a message to
To get all users whose name starts with a ````J````, use the code below.
````objective-c
[MMXUser findByDisplayName:@"J" limit:20 success:^(int totalCount, NSArray *users) {
                
} failure:^(NSError *error) {
                
}];

````

##  Create and send the message
Now we can create the message that we want to send, identify the recipients for the message and send the message.
````objective-c
// MMXUser *johnDoe ...
MMXMessage *message = [MMXMessage messageToRecipients:[NSSet setWithArray:@[johnDoe]] messageContent:@{@"message": @"Hello"}];
[message sendWithSuccess:^{

} failure:^(NSError *error) {

}];

````

##  Receive the message
To be a recipient for incoming messages, notifications are leveraged to be able to listen for these incoming messages.
````objective-c
- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    
    // Indicate that you are ready to receive messages now!
    [MMX enableIncomingMessages];

    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(didReceiveMessage:)
                                                 name:MMXDidReceiveMessageNotification
                                               object:nil];
}

- (void)didReceiveMessage:(NSNotification *)notification {
    MMXMessage *message = notification.userInfo[MMXMessageKey];
    // Do something with the message
}

- (void)viewWillDisappear:(BOOL)animated {
	  [super viewWillDisappear:(BOOL)animated];
  
    [[NSNotificationCenter defaultCenter] removeObserver:self];
}

````

##  Send a delivery confirmation
Once a message is received, this is how a delivery confirmation can be sent.
````objective-c
MMXMessage *message = ...;
[message sendDeliveryConfirmation];

````

##  Receive a delivery confirmation
The sender of a message can receive the delivery confirmation for a sent message with the code below.
````objective-c
- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];

    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(didReceiveDeliveryConfirmation:)
                                                 name:MMXDidReceiveDeliveryConfirmationNotification
                                               object:nil];
}

- (void)didReceiveDeliveryConfirmation:(NSNotification *)notification {
    MMXUser *recipient = notification.userInfo[MMXRecipientKey];
    NSString *messageID = notification.userInfo[MMXMessageIDKey];
}

- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:(BOOL)animated];
  
    [[NSNotificationCenter defaultCenter] removeObserver:self];
}

````

## Handle disconnection
For example, a user can be redirected to the login screen on disconnect with the code below.
````objective-c
- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    
    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(didDisconnect:)
                                                 name:MMXDidDisconnectNotification
                                               object:nil];

}

- (void)didDisconnect:(NSNotification *)notification {
    
    // Indicate that you are not ready to receive messages now!
    [MMX disableIncomingMessages];
    
    // Redirect to the login screen
}

- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:(BOOL)animated];
  
    [[NSNotificationCenter defaultCenter] removeObserver:self];
}

````

##  Advanced:  Wakeup users
If a message is sent to a user who is registered, but not currently online, we provide the capability to provide a mechanism to notify the app that there is a pending incoming message.  This leverages the platform's push technology - in the case of iOS: APNS.

Prerequisite:  Configure APNS for your application.  Please see the detailed documentation [here](https://docs.magnet.com/message/ios/set-up-apns/) to setup APNS for your application.

````objective-c
// In your AppDelegate
#import <MMX/MMX.h>

@implementation AppDelegate

- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {

	//In the case of a silent notification use the following code to see if it is a wakeup notification
	if ([MMXRemoteNotification isWakeupRemoteNotification:userInfo]) {
		//Send local notification to the user or connect via MMXClient
		completionHandler(UIBackgroundFetchResultNewData);
	} else if ([MMXRemoteNotification isMMXRemoteNotification:userInfo]) {
		NSLog(@"userInfo = %@",userInfo);
		//Check if the message is designed to wake up the client
		[MMXRemoteNotification acknowledgeRemoteNotification:userInfo completion:^(BOOL success) {
			completionHandler(UIBackgroundFetchResultNewData);
		}];
	} else {
		completionHandler(UIBackgroundFetchResultNoData);
	}
}

@end
````