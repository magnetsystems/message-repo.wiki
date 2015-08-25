## Background
This use-case represents the private discussion group use-case and will be used to validate the existing APIs and drive new ones.

## Create a channel

To create a channel, use the code below.

````objective-c
MMXChannel *mmxChannel = [MMXChannel channelWithName:@"CompanyPolicies"
                                             summary:@"Stay upto date with the company policies"];

// By DEFAULT, channels are created as private, but setting it anyways for clarity
mmxChannel.isPublic = FALSE;

[mmxChannel createWithSuccess:^{
       
} failure:^(NSError *error) {
       
}];                                                 
````

##  Invite users
Users can be invited to join a channel using the code below.

````objective-c
MMXUser *janeDoe = ...;

[mmxChannel inviteUser:janeDoe comments:@"Subscribe to the Company Policies channel" success:^(MMXInvite *invite) {

} failure:^(NSError *error) {

}];
````

##  Receive the invite
To be a recipient for incoming invites, notifications are leveraged to be able to listen for these incoming invites.
````objective-c
- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];

    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(didReceiveChannelInvite:)
                                                 name:MMXDidReceiveChannelInviteNotification
                                               object:nil];
}

- (void)didReceiveChannelInvite:(NSNotification *)notification {
    // Do something with the invite
    MMXInvite *invite = notification.userInfo[MMXInviteKey];
}

- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:(BOOL)animated];

    [[NSNotificationCenter defaultCenter] removeObserver:self];
}
````

##  Display channel information from invite
To get more information about the MMX channel like name, summary and owner, use the code below.

````objective-c
MMXInvite *janeDoeInvite = ...;
janeDoeInvite.timestamp; // returns the time the invite was sent
janeDoeInvite.comments; // returns @"Subscribe to the Company Policies channel"
janeDoeInvite.sender; // returns inviter

MMXChannel *mmxChannel = janeDoeInvite.channel;
mmxChannel.ownerUsername; // returns owner
mmxChannel.name; // returns @"CompanyPolicies"
mmxChannel.summary; // returns @"Stay upto date with the company policies"
````

##  Accept an invite
Jane can accept the invite using the code below.

````objective-c
// Comments are optional, can be nil
[janeDoeInvite acceptWithComments:@"Thanks" success:^{
        
} failure:^(NSError *error) {
  
}];
````

##  Decline an invite
Jane can decline the invite using the code below.

````objective-c
// Comments are optional, can be nil
[janeDoeInvite declineWithComments:@"Thanks, but I'm transferring to the Berlin office!" success:^(MMXInvite *invite) {
            
} failure:^(NSError *error) {
    
}];
````

## Handling an invite response
When an invite is accepted or declined by an invitee, the inviter can get notified using the following code.

````objective-c
- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];

    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(didReceiveChannelInviteResponse:)
                                                 name:MMXDidReceiveChannelInviteResponseNotification
                                               object:nil];
}

- (void)didReceiveChannelInviteResponse:(NSNotification *)notification {
    MMXInviteResponse *inviteResponse = notification.userInfo[MMXInviteResponseKey];
    NSString *message;
    if (inviteResponse.accepted) {
        message = @"accepted";
    } else {
        message = @"declined";
    }
    NSLog(@"%@ %@ invite to join %@", inviteResponse.sender.username, message, inviteResponse.channel.name);
}

- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:(BOOL)animated];

    [[NSNotificationCenter defaultCenter] removeObserver:self];
}
````