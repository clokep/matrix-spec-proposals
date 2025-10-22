# Proposed Matrix Notifications API

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1tQUOkbygHky_6Te4ZNCju_KV0Phmk1cuJsbf2Ir0Vvs/edit?tab=t.0) to Markdown.

This API allows clients to view their recent notifications, ie. event with have triggered a ‘notify’ in the push API.

GET \_matrix/client/unstable/notifications?access\_token=xxxx\&limit=xx\&since=xx\&only=highlight

Returns:

    {
    	“notifications”:
    	[
    		{
    			“room_id”: “xxxx”,
    			“profile_tag”: “xxxx”,
    			“actions”, [...],
    			“event”: {...},
    			“read”: true,
    			“ts”: xxxx, // time the notification was sent
    		}
    	],
    	next_batch=xxxx
    }

Notifications are listed in the order they were sent, most recent first.

To get more notifications, take the value of ‘next\_batch’ and pass it as the ‘since’ parameter. next\_token is null if no more notifications are available. ‘read’ is true if the user has sent a read receipt for the event being notified for, otherwise false.

The ‘only’ parameter set to ‘highlights’ allows only notifications with the highlight tweak to be returned. Do we need to support filtering on more tweaks than this? If so, what do we filter on / what does the API look like? (Is this tweak present / value true / value something else?)
