# @room notifications in Matrix

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1qRdlg94cr9YXxPCwhW4HgI2oDrqQOUKX5HptZFBGf6o/edit#) to Markdown.

This document outlines the process for supporting @room notifications in Matrix. Currently they are supported by synapse, so synapse will increment the notification count for a room when someone with the required power level sends an @room notification. However, without client support, clients will either highlight / notify for @room notification from people who do not have permission to send them (either step will fix this) or fail to notify for / highlight legitimate @room notifications (this will happen if step 1 but not step 2 is done, but is a less bad failure mode).


## Step 1

Previously, the recommendation for clients was that unsupported conditions always matched. We now recommend they do not match for situations like this where base rules are added on the server that clients don’t understand. This should be a one-line code change that will prevent the client from thinking that room notifications from anyone in a room should notify. The change in js-sdk is <https://github.com/matrix-org/matrix-js-sdk/pull/559>


## Step 2

Implement the `sender_notification_permission` condition. This condition has a `key` property that is an index into the `notifications` object of the room’s `power_levels`. For room notifications, the condition is:

    {
        'kind': 'sender_notification_permission',
        'key': 'room'
    }

And a power_levels event may look like:

    {
        "events_default": 0,
        "invite": 0,
        "state_default": 50,
        "redact": 50,
        "ban": 50,
        "kick": 50,
        "notifications": {
          "room": 50,
        },
        "events": {
          "m.room.avatar": 50,
          "m.room.name": 50,
          "m.room.canonical_alias": 50,
          "m.room.history_visibility": 100,
          "m.room.power_levels": 100
        },
        "users": {
          "@example:matrix.org": 100
        },
        "users_default": 0,
      }

If the specified key is not present in the notifications object (or the notifications object is absent from power_levels), the value of 50 is used.

This value is then compared against the power level of the event sender. If and only if the sender’s power level is equal to or greater than this value, the condition matches.

Implementation in js-sdk: <https://github.com/matrix-org/matrix-js-sdk/pull/562>

Implementation in synapse (including base rule): <https://github.com/matrix-org/synapse/pull/2501>

Proposal for `notifications` in `power_levels`: <https://docs.google.com/document/d/1q6kCQOaqb4IfNuVce7Kg8pXaCY_ZCGRYpRvB0yZkwRU/edit>
