# Ignoring Users Proposal

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1Jex7lDAwmv0KcgyL9oeGfUCsjw0CWSqedPKZ1ViSVis/edit) to Markdown.

## Motivation

It’s important to allow users to “ignore” or “block” abusive users from contacting them. This includes ignoring new invites as well as new messages in existing rooms.

## Potential Behaviour

Potential things to not display from ignored users:

- Messages

- Invites

- Display name / avatar

- State event changes in timeline

- State events in general (including room name and topic)

- Membership in the room

The two major options are:

1. Ignoring all invites and message events from the blocked user, but keeping all other events.

2. Ignoring all events, except “protocol events” which are received as redacted versions.

(_Note:_ Protocol important events cannot be ignored (in general) as otherwise clients will get confused about the type of room, e.g. power levels, join rules, etc.)

Option 1 covers the vast majority of content that users would want blocked, but allows abusive content to be added to room names, topics, user display names, avatars, etc. Option 1 does, however, ensure that everyone’s view of the state of the room is consistent.

Option 2 is possibly more in line with what users would expect, _all_ content from the user is ignored, except very specific protocol required information like power levels, join rules, room membership, etc. Again, the downside of this is that the state of the room may become inconsistent between different users, in particular the room name and topic.

It is worth noting that if the ignored user has set the room name or topic then they’re likely to be an admin in the room ─ in which case the better option for the user may be to simply leave the room entirely.


### Invites from Ignored Users

There are two ways to ignore invites:

1. “Blackholing” incoming invites, i.e. the server accepts them but doesn’t forward to the client.

2. The server auto rejects invites on the user’s behalf.

The main concern with simply blackholing requests is that in the future servers may be partially in rooms they’ve been invited to, and thus ignored invites could be a non trivial resource drain.


### Ignored Events in Sync Response

Should any information about ignored events come down a user’s sync? Doing so would allow:

1. Clients to (optionally) indicate that an ignored message happened. This would reduce confusion when the conversation would seem to “jump”.

2. Indicating that the room name/topic etc. is set, but ignored. The alternative would be for it to look unset, or look to be set to a previous name.

Case 2 is probably necessary to avoid too much confusion.


## Client API

The list of ignored users for a user is stored as account data, under the key \``m.ignored_user_list`\`.

The structure is:

    {
        "ignored\_users": {
            "@test1:example.com": {},
            "@test2:example.com": {}
        }
    }

Where each key is a user to ignore, and the value a dictionary for future customizability.

Following an update of the list, the sync API (across all clients) will immediately start ignoring (or un-ignoring) the user. It is the responsibility of the clients to either:

1. Hide (or show) all associated content of the newly (un-)ignored user.

2. Do a full resync.

The ignore list is updated as a whole and so when updated will come down clients’ sync as the full list. It is up to clients to track the changes if required.


## Conclusion

For now, we opt to do the following:

- ignore all events from the ignored users; redacting any protocol important events

- blackhole incoming invites from ignored users

- send down redacted versions of state events sent by ignored users
