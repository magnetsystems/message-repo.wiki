## Background
This use-case represents the private discussion group use-case and will be used to validate the existing APIs and drive new ones.

## Create MMX channel

To create a ````MMX```` channel, we can use the code below.

````java
String channelName = "MMX";
String channelSummary = "Let's use Slack for team communication regarding MMX";

MMXChannel mmxChannel = new MMXChannel.Builder()
                                      .name(channelName)
                                      .summary(channelSummary)
                                      .setPublic(false)
                                      .build();

mmxChannel.create(new MMXChannel.OnFinishedListener<MMXChannel>() {
  public void onSuccess(MMXChannel result) {
    //success
  }

  public void onFailure(MMXChannel.FailureCode code, Throwable ex) {
    Log.e(TAG, "Exception caught: " + code, ex);
    createResult.set(false);
  }
});
````

##  Invite users
Users can be invited to join a channel using the code below.

````java
MMXUser janeDoe = ...;
String message = "Let's use Slack for MMX!";
mmxChannel.inviteUser(janeDoe, message, new MMXChannel.OnFinishedListener<MMXChannel.MMXInvite>() {
  public void onSuccess(MMXChannel.MMXInvite result) {
    //success
  }

  public void onFailure(MMXChannel.FailureCode code, Throwable ex) {
    Log.e(TAG, "Exception caught: " + code, ex);
  }
});
````

##  Receive the invite
To be a recipient for incoming invites, notifications are leveraged to be able to listen for these incoming invites.
````java
MMX.EventListener inviteListener = new MMX.EventListener() {
  public boolean onMessageReceived(MMXMessage message) {
    return false;
  }

  @Override
  public boolean onInviteReceived(MMXChannel.MMXInvite invite) {
    String comment = invite.getInviteInfo().getComment();
    //display something for the user to accept or decline
    ...
  }
};
MMX.registerListener(inviteListener);
````

##  Display channel information from invite
To get more information about the MMX channel like name, summary and owner, use the code below.

````java
MMXInvite janeDoeInvite = ...;
janeDoeInvite.getTimestamp(); // returns the time the invite was sent
janeDoeInvite.getMessage(); // returns @"Let's use Slack for MMX!"
janeDoeInvite.getSender(); // returns inviter

MMXChannel mmxChannel = janeDoeInvite.getChannel();
mmxChannel.getOwnerUsername(); // returns creator
mmxChannel.getName(); // returns @"MMX"
mmxChannel.getSummary(); // returns @"Let's use Slack for team communication regarding MMX"
````

##  Accept an invite
Jane can accept the invite using the code below.

````java
janeDoeInvite.accept("Great! Thanks.", new MMXChannel.OnFinishedListener<MMXChannel.MMXInvite>() {
  public void onSuccess(MMXChannel.MMXInvite result) {
    //success
  }

  public void onFailure(MMXChannel.FailureCode code, Throwable ex) {
    Log.e(TAG, "Exception caught: " + code, ex);
  }
});
````

##  Decline an invite
Jane can decline the invite using the code below.

````java
janeDoeInvite.decline("Sorry.", new MMXChannel.OnFinishedListener<MMXChannel.MMXInvite>() {
  public void onSuccess(MMXChannel.MMXInvite result) {
    //success
  }

  public void onFailure(MMXChannel.FailureCode code, Throwable ex) {
    Log.e(TAG, "Exception caught: " + code, ex);
  }
});
````

##  Receiving the response to an invitation
The inviter can receive Jane's response.

````java
MMX.EventListener inviteListener = new MMX.EventListener() {
  public boolean onMessageReceived(MMXMessage message) {
    return false;
  }

  @Override
  public boolean onInviteResponseReceived(MMXChannel.MMXInviteResponse inviteResponse) {
    boolean accepted = inviteResponse.isAccepted();
    String responseText = inviteResponse.getResponseText();
    ...
    return true; //consume the event
  }
};
MMX.registerListener(inviteListener);
````
