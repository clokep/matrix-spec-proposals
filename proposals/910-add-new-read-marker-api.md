# Design - Synchronising Read Marker between Matrix clients

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1UWqdS-e1sdwkLDUY0wA4gZyIkRp-ekjsLZ8k6g_Zvso/edit) to Markdown.

This serves as a continuation of [this discussion](https://docs.google.com/document/d/1f9UJdoB7EG7SaUTpumpqOyV6PvVlZnTi8mLGNkNp6n4/edit#heading=h.e5sz2xdkxja8) in which we decided that we need a dedicated API for the RM that is largely similar to that of Read Receipts. With the differences:

- No federation of RM state.

- RM state only visible to the owner.


## Read Marker

To clarify, the RM is essentially a per-user, per-room event ID that indicates to the client that there are unread messages prior to the most recent few. It is separate from the RR such that it is only updated if the previous RM is in the viewport of the user. Currently this is done locally (literally updating a line in the timeline) and has been found unsatisfactory.


## Client-Side

matrix-js-sdk will need to expose a getter and setter on Room objects that will get/set the RM for this room. 

    const eventId = room.getReadMarker();
    room.setReadMarker(otherEventId, rrEventId); // rrEventId is optional and is the value given to the key “m.read”, below.

This will look for the m.fully\_read event for this room (there should only be one) in the live timeline. If the marker is absent, the client should assume that the RM is the earliest event visible to it, and base future updates on that (this would indicate that the room has never been read and has possibly only recently been joined).


### m.fully\_read

The read marker is stored as an m.fully\_read event in the room account data, but we do not allow it to be set via the existing account\_data API.

    {
        "content": {
            "event_id”: “$123456789098765hhjGslf:matrix.org"
        },
        "room_id": "!someroomid:matrix.org",
        "type": "m.fully_read"
    }

To update it, the client sends a PUT.


## Server-Side

    POST /_matrix/client/r0/rooms/%21someroomid%3Amatrix.org/read_markers HTTP/1.1
    Content-Type: application/json

    {
    	“m.fully_read”: “$4536432343kljf:example.com”,
    	“m.read”: “$347926718ewsc:example.com
    }


#### Synapse

Following IRL with Erik, doing this on synapse would be done as follows:

- The REST API hits the RR handler if “m.read” has been set. This is optional and means that we don’t end up doing one call for RM and one separate call for RR, which is the common case when the user has caught up on their scrollback.

- There will be a separate RM handler that will assert forward relativity on the RM event ID and then use the room account data API to store the  m.fully\_read event. The REST API will hit this too.

This will materialise in the files:

- rest/client/v2\_alpha/read\_markers.py : This will handle the above HTTP request, and will hit the handlers/receipts.py to update the RR and handlers/read\_markers.py to update the RM.

- handlers/read\_markers.py : This will update room account data via storage/account\_data.py (add\_account\_data\_to\_room) but only if the event ID is ahead in the stream compared to the one previous. This should be done atomically.


#### POC /w Account Data

Luke did a POC to make sure that the clients could use account data effectively and it seems they can! So the next step will be to implement the above in synapse land.
