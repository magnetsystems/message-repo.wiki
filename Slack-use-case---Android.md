## Background
This use-case represents the private discussion group use-case and will be used to validate the existing APIs and drive new ones.

## Create MMX channel

To create a ````MMX```` channel, we can use the code below.

````java
String channelName = "MMX";
String channelSummary = "Let's use Slack for team communication regarding MMX";

MMXChannel mmxChannel = new MMXChannel.Builder().name(channelName).summary(channelSummary).build();

mmxChannel.create(new CreateCallback() {
  public void onSuccess() {
  }
  
  public void onFailure(MagnetException e) {
      // e.getCode();
  }
});                                                 
````

##  Invite users
Users can be invited to join a channel using the code below.

````java
MMXUser janeDoe = ...;
String message = "Let's use Slack for MMX!";

mmxChannel.inviteUser(janeDoe, message, new InviteCallback() {
  public void onSuccess(MMXInvite invite) {
  }
  
  public void onFailure(MagnetException e) {
      // e.getCode();
  }
});                                                 
````

##  Receive the invite
To be a recipient for incoming invites, notifications are leveraged to be able to listen for these incoming invites.
````java
// Receive message code goes here
// TBD

````

##  Display channel information from invite
To get more information about the MMX channel like name, summary and owner, use the code below.

````java
MMXInvite janeDoeInvite = ...;
janeDoeInvite.getTimestamp(); // returns the time the invite was sent
janeDoeInvite.getMessage(); // returns @"Let's use Slack for MMX!"
janeDoeInvite.getSender(); // returns inviter

MMXChannel mmxChannel = janeDoeInvite.getChannel();
mmxChannel.getOwner(); // returns creator
mmxChannel.getName(); // returns @"MMX"
mmxChannel.getSummary(); // returns @"Let's use Slack for team communication regarding MMX"
````

##  Accept an invite
Jane can accept the invite using the code below.

````java
janeDoeInvite.accept(new InviteCallback() {
  public void onSuccess(MMXInvite invite) {
  }
  
  public void onFailure(MagnetException e) {
      // e.getCode();
  }
});
````

##  Decline an invite
Jane can decline the invite using the code below.

````java
janeDoeInvite.decline(new InviteCallback() {
  public void onSuccess(MMXInvite invite) {
  }
  
  public void onFailure(MagnetException e) {
      // e.getCode();
  }
});
````