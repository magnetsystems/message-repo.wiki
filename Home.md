# Magnet Message
Magnet Message is a platform for sending messages in your native mobile apps for iOS and Android. It's built with the developer in mind to make it super-easy to create those things that your crazy Product Manager/CEO is demanding:

* Allow users inside of your app to chat with each other
* Allow a user to send a message to multiple people at once

You will see how easy it is to implement these capabilities within your app.  Right now, we've focused it on enabling User-to-User communication within your application. However as you stick with us, you'll see us continually adding more and more capabilities to make Magnet Message a complete platform that includes discussion groups, rich messages, targeting and much more in the future.

## Building your first app

* [Android](https://github.com/magnetsystems/message-repo/wiki/Building-your-first-app-on-Android)
* [iOS](https://github.com/magnetsystems/message-repo/wiki/Building-your-first-app-on-iOS)

# Concepts
There are only a few key concepts within Magnet Message that you need to understand to integrate message into your app.

## Message
The Message is the center of Magnet Message - this is the thing that you send to different recipients in the platform.  Simply stated, it has a set of recipients (who you are sending the message to) and the content that needs to be delivered (what you are sending).

Recipients are users (see below) which can be a single user or multiple users.  The message content is a set of name-value pairs that enable a basic structure for a single message to be organized into multiple parts.

## User
Users are the basic abstraction for who and from the message is sent.  Messages are sent from a user to a user or set of users.  This means that there will always be a "from" and "to".  If you want to enable sending a message from a user to another user, the originating user should be logged in (with a unique username & credential).  In order to send a message to another user, the recipient must already be created and registered within the system. 