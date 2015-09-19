# Magnet Message REST APIs

## Background
Magnet Message also offers the ability to call key Message functionality via our simple REST API.  Through the REST API, Server developers can have access to key functionality that can be useful in sending targeted messages to users or broadcasts to channels.  The following documentation will discuss each of these APIs in more detail.

## Sending an In-App Message
Using the REST APIs, messages can be sent directly to a user or a set of users.  To ensure that the REST APIs are used appropriately, only those applications that know the app-id and api-secret are allowed to send messages to users.  This also means that messages are sent to an user's app, not to a specific user per-se.

The following will describe a step-by-step process for sending a message to a user.

1. **Identify and obtain the credentials for the app:** 
An authentic "APP ID" & "Magnet Message API Key" are the necessary credentials for a REST API to send a message to a set of users within a specific application.  These credentials can be found in the Magnet Message Console.
> For users of Sandbox, the Console is found at [https://sandbox.magnet.com/message](https://sandbox.magnet.com/message)
> For installations, the Console is found at https://<servername>:3000
After logging into the Console, you should select the app you wish to send messages to and go to the "Settings" menu.  From there you should locate the  "APP ID" & "Magnet Message API Key" as seen in the following diagram.
![](https://raw.githubusercontent.com/wiki/magnetsystems/message-repo/images/ScreenShotAppIdAPIKey.png)
2. Next, you should have the user name for the users that you want to send the message.
3. Compose the message that you wish to send.
4. Send the message.

## Sending a Public Forum Message