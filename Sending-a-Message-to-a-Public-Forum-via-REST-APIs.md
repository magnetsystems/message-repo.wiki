# Sending a Message to a Public Forum via REST APIs

## Background

With the Magnet Message REST APIs, you can send messages to Public Forums via REST APIs.  This enables functionality like public broadcasts to be built easily with some simple calls.

## Getting Your Credentials
To ensure that the REST APIs are used appropriately, only those applications that know the app-id and api-secret are allowed to send messages to users.  This also means that messages are sent to an user's app, not to a specific user per-se.

An authentic "APP ID" & "Magnet Message API Key" are the necessary credentials for a REST API to send a message to a set of users within a specific application.  These credentials can be found in the Magnet Message Console.

> * For users of Sandbox, the Console is found at [https://sandbox.magnet.com/message](https://sandbox.magnet.com/message)
> * For installations, the Console is found at https://\<servername\>:3000

After logging into the Console, you should select the app you wish to send messages to and go to the "Settings" menu.  From there you should locate the  "APP ID" & "Magnet Message API Key" as seen in the following diagram.

![](https://raw.githubusercontent.com/wiki/magnetsystems/message-repo/images/ScreenShotAppIdAPIKey.png)

## Sending a Message to a Public Forum

Using the REST APIs you can send a message to any Public Forum.  The following will describe a step-by-step process for sending a message to a Public Forum.

### Decide on which Channel to send a message to:


