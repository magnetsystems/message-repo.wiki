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

To send a message, you need to decide which Channel you wish to send the message to. The "GET Topic" REST API is the best way to retrieve these Channels.

> NOTE:  The term "Topic" is used here instead of Channel.  This is a temporary inconsistency which will be addressed in a subsequent release.

```
http://<server>:<port>/mmxmgmt/api/v1/topics?topicName=<Display Name pattern>
```

> *NOTE:* 

> For Sandbox, the server and port are:  https://prod-mmx-001.magnet.com:5221

> For installations, the server port by default is 5221

The following 'CURL' command will illustrate a request that finds a Channel by a name pattern.

*Find all channels*
```
curl -X GET\
    -H "X-mmx-app-id:<app_id>" \
    -H "X-mmx-api-key:<api_key> \
    -H "Content-Type: application/json"
    https://localhost:5221/mmxmgmt/api/v1/topics
```

*Find channels that match the pattern "comp"*
```
 curl -X POST \
     -H "X-mmx-app-id: <valid-app-id>" \
     -H "X-mmx-api-key: <valid-api-key>" \
     -H "Content-Type: application/json" \
     -d '{"content":"I would like to recommend a new restaurant to you all",
	"messageType":"normal","contentType":"text"}' \         
         http://localhost:5220/mmxmgmt/api/v1/topics/restaurant/publish
```

*The response object with be a JSON payload as follows:*

```
{
    "results": [
        {
            "topic": "company_announcements",
            "collection": false,
            "subscriptionCount": 1,
            "description": "Channel for company-wide announcements",
            "displayName": "Company Announcements",
            "creationDate": "2015-04-15T19:10:49.838Z",
            "modificationDate": "2015-04-15T19:10:49.840Z",
            "persistent": true,
            "maxItems": 43200,
            "maxPayloadSize": 2097152,
            "publisherType": "anyone",
            "tags": [
            ],
            "subscriptionEnabled": true
        },
        {
            "topic": "lunch_buddies",
            "collection": false,
            "subscriptionCount": 0,
            "description": "The hardest decision of the day",
            "displayName": "Lunch Buddies",
            "creationDate": "2015-04-16T05:41:43.012Z",
            "modificationDate": "2015-04-16T05:41:43.014Z",
            "persistent": true,
            "maxItems": 43200,
            "maxPayloadSize": 2097152,
            "publisherType": "anyone",
            "tags": [
            ],
            "subscriptionEnabled": true
        }
    ],
    "total": 2,
    "offset": 0,
    "size": 100
}
```


| Name          | Description           |
| ------------- | ----------------------|
|topic	Topic   |identifier
|collection	|Boolean notes if the topic is part of a collection|
|subscriptionCount|	Number of subscribers to the topic|
|description	|Description of the topic|
|displayName	|Display name to use for the topic|
|creationDate	|Topic creation date and time|
|modificationDate  |Date and time the topic was last modified|
|persistent	|Boolean notes if the topic is persistent|
|maxItems	|Maximum number of items in the topic|
|maxPayloadSize	|Sets the maximum payload size|
|publisherType	|Sets who is allowed to publish to the topic|
|tags	|Lists tags that are associated with the topic|
|subscriptionEnabled	|Boolean notes if subscription is enabled for the topic|
|total	|Total number of topics returned|
|offset	|Number of results skipped|
|size	|Number of results that were allowed to be returned|

### Compose the message to Send ###
The message that you would want to send to the channel.  The message content can be a set of "name-value" pairs that can be delivered as a message.  This should be set as JSON list of name-value pairs.

The following represents the content name value pairs of 'message' and 'date'.
```
{"message":"Company Lunch is Served.", "cuisine":"Italian"}
```

### Send the message to the Public Forum (Channel)  ###
To send a message, we now collect the results of the prior requests to pull together the necessary elements for this request.  To make this request, the APP_ID and API_KEY must be provided as part of the HTTP Header.  The following `CURL` command will be able to make the proper request:

```
 curl -X POST \
            -H "X-mmx-app-id: <valid-app-id>" \
            -H "X-mmx-api-key: <valid-api-key>" \
            -H "Content-Type: application/json" \
            -d '{"content": {"message":"Company lunch is served",
			 "messageType":"normal",
			 "contentType":"text"
			}}' \  https://prod-mmx-001.magnet.com:5221/mmxmgmt/api/v1/topics/company_announcements/publish

curl -X POST -H "X-mmx-app-id:gx4ieq8sj0r" -H "X-mmx-api-key:d93ad8bb-2684-4446-a152-76893bf09928" -H "Content-Type: application/json" -d '{"content": {"message":"I would like to recommend a new restaurant to you all", "messageType":"normal", "contentType":"text"}}' https://prod-mmx-001.magnet.com:5221/mmxmgmt/api/v1/topics/<channel name>/publish
```