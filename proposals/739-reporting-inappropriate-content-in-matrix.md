# Reporting Inappropriate Content Proposal

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/15cUuF0VyBMtNIcyFqXvEmXsMURLgXzMOIW33qHoi89A/edit) to Markdown.

## Motivation

It’s important to let users flag content in Matrix as inappropriate, reporting it to server admins and/or room moderators so they can intervene as required.


## Behaviour

For now (required for iOS app review approval), we:

- Provide a button on the contextual per-message menu labelled “Report content”

- Tapping “report content” button provides a prompt (may be left blank) to enter a description of the problem content.

- After hitting submit, user is also given the option to ignore content from this user (using the new Ignoring User API).

For now, the server will just log reputation data for the server admin to peruse as required. In future, it could relay into an #abuse:server style room where interested admins could lurk, or some other mechanism for notifying admins or room moderators.

In future we expect this will evolve, be complemented, or be replaced with a generic +1 or -1 upvote/downvote style API to let users both ‘like’ and ‘dislike’ content. Such reputation data would be stored in some decentralised fashion and used as a basis for automated spam/abuse profiling and perhaps content curation, but this is **entirely** out of scope for now.


## Client API

To report a message as abusive, you POST some JSON to `/_matrix/client/r0/room/${room_id}/report` with structure:

    {
        event_id: "$12345784612:matrix.org",
        score: -100,
        reason: "i don't like this"
    }

- “event_id” is the message being reported as abusive

- “score” is a metric to let the user rate the severity of the abuse. It ranges from -100 “most offensive” to 0 “inoffensive”. In future, positive scores might indicate positive content that should be highlighted positively.

- “reason” is the description given by the end user as to why they are flagging the content. It may be blank.

