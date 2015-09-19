# Creating your first REST Integration

## Background
Magnet Message also offers the ability to call key Message functionality via our simple REST API.  Through the REST API, Server developers can have access to key functionality that can be useful in sending targeted messages to users or broadcasts to channels.  The following documentation will discuss each of these APIs in more detail.

## Getting Your Credentials
To ensure that the REST APIs are used appropriately, only those applications that know the app-id and api-secret are allowed to send messages to users.  This also means that messages are sent to an user's app, not to a specific user per-se.

An authentic "APP ID" & "Magnet Message API Key" are the necessary credentials for a REST API to send a message to a set of users within a specific application.  These credentials can be found in the Magnet Message Console.

> * For users of Sandbox, the Console is found at [https://sandbox.magnet.com/message](https://sandbox.magnet.com/message)
> * For installations, the Console is found at https://\<servername\>:3000

After logging into the Console, you should select the app you wish to send messages to and go to the "Settings" menu.  From there you should locate the  "APP ID" & "Magnet Message API Key" as seen in the following diagram.

![](https://raw.githubusercontent.com/wiki/magnetsystems/message-repo/images/ScreenShotAppIdAPIKey.png)

## Sending an In-App Message
Using the REST APIs, messages can be sent to specific users within a specific application.  The following will describe a step-by-step process for sending a message to a user.

### Decide on whom you wish to address the message to:  
To send a message, you need to decide whom you wish to send the message to.  The "GET User" REST API is the best way to retrieve these users.

```
http://<server>:<port>/mmxmgmt/api/v1/users?name=<Display Name pattern>
```

> *NOTE:* 

> For Sandbox, the server and port are:  https://prod-mmx-001.magnet.com:5221

> For installations, the server port by default is 5221

To make this request, the APP_ID and API_KEY must be provided as part of the HTTP Header.  The following `CURL` command will be able to make the proper request:

*Find all users*
```
curl -X GET\
  -H "X-mmx-app-id:<app_id>" \
  -H "X-mmx-api-key:<api_key> \
  -H "Content-Type: application/json" https://localhost:5221/mmxmgmt/api/v1/users
```

*Find users that match the pattern 'j'*
```
curl -X GET\
  -H "X-mmx-app-id:<app_id>" \
  -H "X-mmx-api-key:<api_key> \
  -H "Content-Type: application/json" https://localhost:5221/mmxmgmt/api/v1/users?name=j
```

The response object will be a JSON as follows:

```
{
    "size": 10,
    "offset": 0,
    "total": 2,
    "results": [
        {
            "username": "johndoe",
            "name": "John Doe",
            "email": "john.doe@magnet.com",
            "creationDate": "2015-02-25T19:37:17.815+0000",
            "modificationDate": "2015-02-25T19:37:17.815+0000"
        },
        {
            "username": "janedoe",
            "name": "Jane Doe",
            "email": "jane.doe@magnet.com"",
            "creationDate": "2015-02-25T19:37:17.600+0000",
            "modificationDate": "2015-02-25T19:37:17.600+0000"
        }
    ]
}
```

### Compose the message:
The message that you would want to send to the users.  The message content can be a set of "name-value" pairs that can be delivered as a message.  This should be set as JSON list of name-value pairs.

The following represents the content name value pairs of 'message' and 'date'.
```
{"message":"Your order is ready for pick up.", "date":"09192015"}
```

### Send the message.
To send a message, we now collect the results of the prior requests to pull together the necessary elements for this request.  To make this request, the APP_ID and API_KEY must be provided as part of the HTTP Header.  The following `CURL` command will be able to make the proper request:

```
 curl -X POST \
            -H "X-mmx-app-id: <valid-app-id>" \
            -H "X-mmx-api-key: <valid-api-key>" \
            -H "Content-Type: application/json" \
            -d '{"recipientUsernames": ["user1", "user2"], \
            "content": {"message":"Your order is ready for pick up.", "date":"09192019},"receipt": false' \
            https://<server name>:<server port>/mmxmgmt/api/v1/send_message
```

> *NOTE:*

> For Sandbox, the server and port are:  https://prod-mmx-001.magnet.com:5221

> For installations, the server port by default is 5221

The response object with be a JSON payload as follows:

```
{
  "count": {
    "requested": 3,
    "sent": 1,
    "unsent": 2
  },
  "sentList": [
    {
      "messageId": "bc7aadf5a52ffa93488db04ba273a51a",
      "deviceId": null,
      "recipientUsername": "jen"
    }
  ],
  "unsentList": [
    {
      "recipientUsername": "amazingjoe",
      "code": 48,
      "message": "Username not found"
    },
    {
      "recipientUsername": "xyz",
      "code": 48,
      "message": "Username not found"
    }
  ]
}
```

| Name          | Description           |
| ------------- | ----------------------|
|count	        | **requested:** Count of devices matching the request; **sent:** Count of devices the message is sent to; **unsent:** Count of devices the message was NOT sent to|
| sentList      | **messageId:** Identifier for the message; **deviceId:** Device identifier the message is sent to (“null” in this example, since the recipientUserId was used to send the message); **recipientUsername:** Identifier for the person the message is sent to|
| unsentList    | **recipientUsername:** Identifier for the person the message is sent to; **code:** Error code (numeric value other than 200); **message:** Error message indicating the reason message delivery failed|