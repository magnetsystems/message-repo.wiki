## Background
This use-case represents the public forum use-case and will be used to validate the existing APIs and drive new ones.

## Discover channels

Let's say we are interested in following San Francisco sports teams. To find all channels starting with ````SF````, we can use the code below.

````java
int limit = 10;
String prefix = "SF";

MMXChannel.channelsStartingWith(prefix, limit, new GetCallback<MMXChannel>() {
  public void onSuccess(Set<MMXChannel> results) {
  }

  public void onFailure(MagnetException e) {
      // e.getCode();
  }
});
````

##  Show the Follow/Unfollow button
After discovering a channel, a Follow/Unfollow button can be displayed appropriately using the code below.

````java
MMXChannel sfGiantsChannel = ...;
if (sfGiantsChannel.isSubscribed()) {
    NSLog(@"I'm following the Giants!")
    Log.d("follow", "I'm following the Giants!");
}
````

##  Follow a team
To follow a team, use the code below.

````java
MMXChannel sfGiantsChannel = ...;
// If I'm not following the Giants already, follow them now.
if (!sfGiantsChannel.isSubscribed()) {
    sfGiantsChannel.subscribe(new SubscribeCallback() {
      public void onSuccess() {
      }

      public void onFailure(MagnetException e) {
          // e.getCode();
      }
    });
}
````

##  Unfollow a team
To unfollow a team, use the code below.

````java
MMXChannel sfSealsChannel = ...;
// If I'm following the Seals already, unfollow them now.
if (sfSealsChannel.isSubscribed()) {
    sfSealsChannel.unSubscribe(new SubscribeCallback() {
      public void onSuccess() {
      }

      public void onFailure(MagnetException e) {
          // e.getCode();
      }
    });
}
````

##  See who else is following the Giants
To see other followers for a team, use the code below.

````java
MMXChannel sfGiantsChannel = ...;
sfGiantsChannel.getSubscribers(new GetCallback<MMXUser>() {
  public void onSuccess(Set<MMXUser> results) {
  }

  public void onFailure(MagnetException e) {
      // e.getCode();
  }
});
````

##  Get Giants related content posted in the last hour
Use the code below.

````java
MMXChannel sfGiantsChannel = ...;
DateTime dateTime = new DateTime().minusHours(1);
Date anHourAgo = dateTime.toDate();
Date now = new Date();
int limit = 100;
boolean ascending = false;

sfGiantsChannel.fetchMessages(anHourAgo, now, limit, ascending, new GetCallback<MMXMessage>() {
  public void onSuccess(int totalCount, Set<MMXMessage> results) {
  }

  public void onFailure(MagnetException e) {
      // e.getCode();
  }
});
````