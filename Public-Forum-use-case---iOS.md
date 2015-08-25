## Background
This use-case represents the public forum use-case and will be used to validate the existing APIs and drive new ones.

## Create Public Channel
To create a Magnet Message Channel, we can use the code below.
````objective-c
MMXChannel *mmxChannel = [MMXChannel channelWithName:@"SF Giants"
                                             summary:@"Get the inside scoop on the San Francisco Giants"];
 
mmxChannel.isPublic = YES;
 
[mmxChannel createWithSuccess:^{
 
} failure:^(NSError *error) {
 
}];  
````

## Discover channels

Let's say we are interested in following San Francisco sports teams. To find all channels starting with ````SF````, we can use the code below.

````objective-c
[MMXChannel channelsStartingWith:@"SF"
                           limit:10
                         success:^(int totalCount, NSArray *channels) {
 }
                         failure:^(NSError *error) {
        
}];

````

##  Check channel subscription
After discovering a channel, check if the current user is subscribed to the channel using the code below.

````objective-c
MMXChannel *sfGiantsChannel = ...;
if (sfGiantsChannel.isSubscribed) {
    NSLog(@"I'm following the Giants!");
}

````

##  Subscribe to a channel
To subscribe to a channel use the code below.

````objective-c
MMXChannel *sfGiantsChannel = ...;
[sfGiantsChannel subscribeWithSuccess:^{
    
} failure:^(NSError *error) {
    
}];

````

##  Unsubscribe from a channel
To unsubscribe from a channel, use the code below.

````objective-c
MMXChannel *sfSealsChannel = ...;
[sfSealsChannel unSubscribeWithSuccess:^{
    
} failure:^(NSError *error) {
    
}];

````

##  Get channel subscribers 
To see other followers for a team, use the code below.

````objective-c
MMXChannel *sfGiantsChannel = ...;
[sfGiantsChannel subscribersWithSuccess:^(int totalCount, NSArray *subscribers) {
        
} failure:^(NSError *error) {
        
}];
````

##  Get messages published on a channel
Use the code below.

````objective-c
MMXChannel *sfGiantsChannel = ...;
NSDateComponents *dateComponents = [[NSDateComponents alloc] init];
dateComponents.hour = -1;

NSCalendar *theCalendar = [NSCalendar currentCalendar];
NSDate *now = [NSDate date];
NSDate *anHourAgo = [theCalendar dateByAddingComponents:dateComponents toDate:now options:0];

[sfGiantsChannel fetchMessagesBetweenStartDate:anHourAgo
                                       endDate:now
                                         limit:10
                                     ascending:NO
                                       success:^(int totalCount, NSArray *messages) {

                                     } failure:^(NSError *error) {

            }];
````