## Background
This use-case represents the private discussion group use-case and will be used to validate the existing APIs and drive new ones.

## Create MMX channel

To create a ````MMX```` channel, we can use the code below.

````objective-c
MMXChannel *mmxChannel = [MMXChannel channelWithName:@"MMX"
                                             summary:@"Let's use Slack for team communication regarding MMX"];

[mmxChannel createWithSuccess:^{
       
} failure:^(NSError *error) {
       
}];                                                 
````

##  Invite users
Users can be invited to join a channel using the code below.

````objective-c
MMXUser *janeDoe = ...;

[mmxChannel inviteUser:janeDoe message:@"Let's use Slack for MMX!" success:^(MMXInvite *invite) {

} failure:^(NSError *error) {

}];
````

##  Receive the invite
To be a recipient for incoming invites, notifications are leveraged to be able to listen for these incoming invites.
````objective-c
- (void)viewDidLoad {
    [super viewDidLoad];

    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(didReceiveChannelInvite:)
                                                 name:MMXDidReceiveChannelInvitationNotification
                                               object:nil];
}

- (void)didReceiveChannelInvite:(NSNotification *)notification {
    // Do something with the invite
}

- (void)dealloc {
    [[NSNotificationCenter defaultCenter] removeObserver:self];
}

````

##  Display channel information from invite
To get more information about the MMX channel like name, summary and owner, use the code below.

````objective-c
MMXInvite *janeDoeInvite = ...;
janeDoeInvite.timestamp; // returns the time the invite was sent
janeDoeInvite.message; // returns @"Let's use Slack for MMX!"
janeDoeInvite.sender; // returns inviter

MMXChannel *mmxChannel = janeDoeInvite.channel;
mmxChannel.owner; // returns creator
mmxChannel.name; // returns @"MMX"
mmxChannel.summary; // returns @"Let's use Slack for team communication regarding MMX"
````

##  Accept an invite
Jane can accept the invite using the code below.

````objective-c
[janeDoeInvite acceptWithSuccess:^(MMXInvite *invite) {
            
} failure:^(NSError *error) {
    
}];
````

##  Decline an invite
Jane can decline the invite using the code below.

````objective-c
[janeDoeInvite declineWithSuccess:^(MMXInvite *invite) {
            
} failure:^(NSError *error) {
    
}];
````