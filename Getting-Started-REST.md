# Magnet Message REST APIs

## Background
Magnet Message also offers the ability to access some of the APIs via a REST API.  Through the REST API, developers can send a message to one or many users and post messages to a Public Forum.  All messages sent via the REST API are sent as the user "serveruser".

## Sending an In-App Message
In order to send an in-app message to a single user or set of users, there are a couple of pieces of required information.

1. Obtain the credentials for the application that you'd like to send to.  These are the app_id and the API key.  By logging into the Console (e.g. the Sandbox Console), you should be able to find the app_id & api_key under "Settings".
![](https://raw.githubusercontent.com/wiki/magnetsystems/message-repo/images/ScreenShotAppIdAPIKey.png)
2. Next, you should have the user name for the users that you want to send the message.
3. Compose the message that you wish to send.
4. Send the message.

## Sending a Public Forum Message