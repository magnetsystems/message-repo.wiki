## Background
This use-case represents the public forum use-case and will be used to validate the existing APIs and drive new ones.

## Discover channels

Let's say we are interested in following San Francisco sports teams. To find all channels starting with ````SF````, we can use the code below.

````objective-c
[MMXChannel channelsStartingWith:@"SF"
                           limit:10
                         success:^(int totalCount, NSSet *channels) {
 }
                         failure:^(NSError *error) {
        
}];
````

##  Show the Follow/Unfollow button
After discovering a channel, a Follow/Unfollow button can be displayed appropriately using the code below.

````objective-c
MMXChannel *sfGiantsChannel = ...;
if (sfGiantsChannel.isSubscribed) {
    NSLog(@"I'm following the Giants!")
}
````

##  Follow a team
To follow a team, use the code below.

````objective-c
MMXChannel *sfGiantsChannel = ...;
// If I'm not following the Giants already, follow them now.
if (!sfGiantsChannel.isSubscribed) {
    [sfGiantsChannel subscribeWithSuccess:^{
        
    } failure:^(NSError *error) {
        
    }];
}
````

##  Unfollow a team
To unfollow a team, use the code below.

````objective-c
MMXChannel *sfSealsChannel = ...;
// If I'm following the Seals already, unfollow them now.
if (sfSealsChannel.isSubscribed) {
    [sfSealsChannel unSubscribeWithSuccess:^{
        
    } failure:^(NSError *error) {
        
    }];
}
````

##  See who else is following the Giants
To see other followers for a team, use the code below.

````objective-c
MMXChannel *sfGiantsChannel = ...;
[sfGiantsChannel subscribersWithSuccess:^(NSSet *subscribers) {
        
} failure:^(NSError *error) {
        
}];
````

##  Get Giants related content posted in the last hour
Use the code below.

````objective-c
MMXChannel *sfGiantsChannel = ...;
NSDateComponents *dateComponents = [[NSDateComponents alloc] init];
dateComponents.hour = -1;

NSCalendar *theCalendar = [NSCalendar currentCalendar];
NSDate *now = [NSDate date];
NSDate *anHourAgo = [theCalendar dateByAddingComponents:dateComponents toDate:now options:0];

[sfGiantsChannel fetchMessagesFrom:anHourAgo
                                to:now
                             limit:100
                         ascending:NO
                           success:^(NSSet *messages) {

                           } failure:^(NSError *error) {

        }];
````