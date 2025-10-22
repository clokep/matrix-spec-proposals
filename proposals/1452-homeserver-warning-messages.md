# Homeserver warning messages proposal

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1tQUOkbygHky_6Te4ZNCju_KV0Phmk1cuJsbf2Ir0Vvs/edit?tab=t.0) to Markdown.

## Problem

Homeserver hosts want to place limits on the amount of resources that the HS is able to use. Users need to know when the HS has reached these limits. Sometimes this will be signalled via error codes returned when an operation fails because of a resource limit. This proposal, however, deals with a different case where no operations are currently failing for a user but some limit has been reached and the functionality of the HS is impaired in a way they should be made aware of.


## Solution

The server will signal to the client via the server notices channel, it will do so via pinned message. The server will identify the server notices channel to the client via room tags.

Homeserver notices are sent in the ‘server notices’ room, as normal messages (`m.room.message`) with `msgtype` of `m.server_notice`. The type of notice is indicated by the `server_notice_type` field.

The current set of homeserver notices is then defined by the ‘pinned messages’ in that room. The format of events themselves follow. Any pinned messages in the server notices room of type m.server\_notice are displayed in whatever way the client chooses to display a server notice and not as a normal pinned message in the server notices room. Any pinned messages of other types are displayed as they would be otherwise (ie. as pinned messages in the server notices room). Homeserver notice messages must be ignored in rooms other than the server notices room.


#### Defined Types

    m.server_notice.usage_limit_reached

A usage limit has been reached on the server and functionality is now impaired in some way. The `limit_type` field specifies what type of limit has been reached and, by implication, what functionality is impaired and in what way.

The user should be made aware that some people on the system may be unable to access it and therefore may not be able to see their messages.

Custom fields:

`admin_contact` - A URI giving a contact method for the server administrator. The user may contact this person to have the limit raised. Eg. ‘mailto:<server.admin@example.com>’. Required.

`limit_type` - A string indicating what type of usage limit has been reached. Currently must be, `monthly_active_user`, meaning the number of active users in the past 30 days has been reached and new sessions are now being refused.


#### Example event content

When notifying the client that the server has reached its limit the content of the `m.room.message` event looks like:-


    {
    'body': ’Human readable reason for why the HS is blocked’,
    'msgtype': ’m.server_notice’,
    'server_notice_type': ’m.server_notice.usage_limit_reached’,
    'admin_contact':’mailto:server.admin@example.com’,
    'limit_type': ‘monthly_active_user’,
    }


#### Server notice room tags

The server will set an `m.server_notice `tag on the server notices room. It is worth noting that old clients will display this tag literally as "m.server\_notice".


## Historic discussion of the various approaches considered.

## Warning Messages

### Option 1: State Events

Homeserver notices are sent in the ‘server notices’ room. They are state events with a type \`prefixed with `m.server_notice.`. There may therefore only be one server notice message of each type active at any given time. A server notice message has a body like an m.room.message which clients can display if they don’t understand the specific event type. When a client does understand the given event type, the semantic meaning of the event is defined by the type, with any additional necessary information given as custom fields to the event. The server will send another state event setting the state to the empty object when that server notice message no longer applies. Homeserver notice messages must be ignored in rooms other than the server notices room.


#### Defined Types

    m.server_notice.usage_limit_reached

A usage limit has been reached on the server and functionality is now impaired in some way. The `limit_type` field specifies what type of limit has been reached and, by implication, what functionality is impaired and in what way.

The user should be made aware that some people on the system may be unable to access it and therefore may not be able to see their messages.

Custom fields:

`admin_contact` - A URI giving a contact method for the server administrator. The user may contact this person to have the limit raised. Eg. ‘mailto: <server.admin@example.com>’. Required.

`limit_type` - A string indicating what type of usage limit has been reached. Currently must be, `monthly_active_user`, meaning the number of active users in the past 30 days has been reached and new sessions are now being refused.


### Option 2: Pinned Messages

Homeserver notices are sent in the ‘server notices’ room, but as normal messages. The current set of homeserver notices is then defined by the ‘pinned messages’ in that room. The events themselves are as in option 1 except without being state events. Any pinned messages in the server notices room of type m.server\_notice.\* are displayed in whatever way the client chooses to display a server notice and not as a normal pinned message in the server notices room. Any pinned messages of other types are displayed as they would be otherwise (ie. as pinned messages in the server notices room).


## Server Notices Room

In both of these options, a client needs a way of knowing what room is the server notices room.


### Option 1: /client/config data

Add /client/config to match /media/config with an optional key `m.server_notice_room` whose value is a string containing the room\_id to be treated as the server notices room.

- Con: Clients would only pick up a change on reload / if they polled the endpoint.


### Option 2: Flag in room account\_data

The server could add a `m.server_notice_room` key to the account data for the room whose value is `true` to indicate that this room is a server\_notices room.

- Con: Pollutes the user account data namespace a bit with the server injecting stuff into it.

- Con: Users could set a room to be a server\_notices room themselves if they really wanted, which doesn't make a lot of sense (servers that know about the flag could prevent the user from setting it)


### Option 3: Flag in the room object in the sync stream

Server could add a `server_notice_room` flag in the object that comes down the sync

- Con: Adds more stuff to the sync protocol rather than re-using existing paradigms.


### Option 4: State event in the room or on the create event

Add a new state event or append to the room create event a flag to indicate that the room is a server notice room. Similar to suggestions in [matrix-doc#423](https://github.com/matrix-org/matrix-doc/issues/423).

- Con: Would allow the admin of any room the user joins to mark that room as a 'server notices' room, therefore giving them the ability to make server notices appear in their client. I think this is a deal-breaker for this option.


### Option 5: Room Tag

Use an m.server\_notice room tag.

- Con: Assuming we use `m.server_notice`, in older Riot (and probably other clients) would display the tag as literally "m.server\_notice", so it feels like we'd need to wait a bit before rolling this out so clients could be told about this flag to try & minimise it appearing like this.

- Would also allow the user to mark / unmark the room as a server notices room, same as option 2.


## Conclusion

We're going with pinned messages (option 2) and room tags (option 5) as that seems to be where the consensus is: it re-uses existing bits of the spec and room tags also help clients that don't know about this specific room tag to handle the room the right way (Dave also submitted https\://github.com/matrix-org/matrix-doc/pull/1457 to fix the confusion in the room tags spec so this has a more solid basis).
