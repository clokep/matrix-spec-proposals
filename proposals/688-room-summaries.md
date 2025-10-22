# Room Summary proposal<br>(was: Calculating room names serverside.)

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/11i14UI1cUz-OJ0knD5BFu7fmT6Fo327zvMYqfSAR7xs/edit#) to Markdown.

## Problem:

Currently we rely on clients to calculate room names themselves using a somewhat complicated and flawed 8-step process (<https://matrix.org/docs/spec/client_server/r0.3.0.html#calculating-the-display-name-for-a-room>).

This has the following problems:

- When we lazy-load room members (as per [MSC1277](https://github.com/matrix-org/matrix-doc/issues/1227)) we don’t necessarily have the full set of room members available in order to correctly calculate the room name.

- It is cumbersome for clients to implement (pretty much every client implementor I know of has complained about the complexity and has asked why the server doesn’t generate it)

- The algorithm is too complicated to be implemented consistently - for instance Riot/iOS and Riot/Web currently don’t generate the same names

- The algorithm can result in the name of a room changing unpredictably when the membership changes

- We expect to see more unnamed group chats in future (and arguably the only reason that small private group chats get named all the time in Matrix is because the issues above make the room unusable otherwise).


## Solution (updated July 22nd 2018, to incorporate what was previously the ‘alternative proposal’)

We add a new section to the /sync response for a given room called ‘summary’. This is similar to the ‘unread_notifications’ section; it’s used for updating the client whenever the aggregate information calculated about the room changes. (In fact, should we move unread_notifications into this summary section?)

A room summary section for a room would have the following fields:

**m.heroes:**

> present only if the room has no m.room.name or m.room.canonical_alias. Lists the mxids of the first 5 members in the room who are currently joined or invited (ordered by stream ordering as seen on the server, to avoid it jumping around if/when topological order changes). As the heroes’ membership status changes, the list changes appropriately (sending the whole new list in the next /sync response). This list always excludes the current logged in user. If there are no joined or invited users, it lists the parted and banned ones instead. Servers can choose to send more or less than 5 members if they must, but 5 seems like a good enough number for most naming purposes. Clients should use all the provided members to name the room, but may truncate the list if helpful for UX.

**m.joined_member_count:**

> the number of m.room.members in state ‘joined’ (including the syncing user)

**m.invited_member_count:**

> the number of m.room.members in state ‘invited’

If the room is a tagged as a DM, we should use the same rules as below to name it (at least for the current DM semantics, where a DM can contain both a primary user as well as secondary ones). As the primary user will always have joined first, they will be first in the list. This is likely to change in future if we make DMs immutable, or if we want to filter out bots from ever being heroes.

If the client is not lazy-loading members, then it should already know all the members of the room, and so be able to resolve the heroes’ mxids to displayname/avatar_url data.

If the client is lazy-loading members (by specifying lazy_load_members: true in sync’s room event filter) then the server must include the membership events for the hero mxids in the the state block of the /sync response for the hero mxids (unless the server thinks the client already knows about them, thanks to having already sent them in a sync response).

Clients may choose to pick avatars for nameless & avatarless rooms based on the heroes’ avatars.

Example:

    'summary': {
        'm.heroes': [
            '@Amandine:matrix.org',
            '@erikj:jki.re',
            '@neilj:matrix.org',
            '@richvdh:matrix.org',
            '@dave:dbkr.me'
        ]
        'm.joined_member_count': 1234,
        'm.invited_member_count': 2
    }

The fields in the summary block appear in the /sync response whenever they change. In other words, if the m.joined_member_count changes but the heroes don’t, then only the m.joined_member_count field will appear. If a field is removed from the summary block, it should be set to ‘m.foo’: undef to indicate deletion. In practice, none of m.heroes, m.joined_member_count or m.invited_member_count have deletion semantics.

The client must turn this into an internationalised room name as follows:

1. If m.room.name is set and non-empty, use that.

2. If m.room.canonical_alias is set, use that.

3. (Never use m.room.aliases).

4. If the number of heroes is equal to (m.joined_member_count + m.invited_member_count - 1) then resolve the mxids to displaynames via state events and concatenate them together in an internationalised manner, e.g: “Matthew, Amandine and Erik”. Clients may choose to disambiguate ambiguous displaynames based on their local view of the membership of the room if it makes sense for their UX - e.g. “Matthew (@matthew:matrix.org), Matthew (@matthew:arasphere.net) and Erik”.

5. Else: “Matthew, Amandine, Erik, Dave, Rich vdH and 1,231 others” (calculating the correct value for ‘others’ from the counts)

6. If (m.joined_member_count + m.invited_member_count) <= 1 then “Empty Room (was Mjark and Kegan)” (if there are any entries in m.heroes, otherwise just “Empty Room”).

Note on performance: In the past we shied away from this as we don’t maintain the necessary data to name a room. However, nowadays servers like Synapse have the code & data available to calculate the room name themselves (we do it already when sending email notifications for instance).


## Issues:

- I’m not sure this makes things much simpler for clients. But we need to do it anyway to handle lazy-loaded rooms.

  - Perhaps we should do the whole ‘m.room.name or m.room.canonical_alias’ dance serverside? But that feels really quite denormalised.


## Historical:

Originally this proposal suggested sending displaynames rather than mxids to the client, resulting in:

- Do we need to disambiguate displaynames serverside? What if we want to change how we disambiguate? (e.g. if the mxid should be presented differently - as a colour coded hash, or just formatted differently to make it less ugly)?

  - Instead perhaps we should just use normal m.room.member events instead of m.display_names. The first 5 members synced in the initial sync of a room could be used for this, except this goes wrong when they part.

    - Perhaps instead m.display_names should be m.named_mxids and list the mxids of the 5 users who should be used to name the room (and these must be sent as m.room.members, just as we do with other lazy-loaded mxids). **← this is probably the best solution, but means the client has to do about as much work to do as it ever did to calculate the name.**

  - Having the explicit mxids for these 5 members could also be useful for displaying fancy default avatars for the room

  - ...and decorate members in general with an ambiguous flag to let the client know if their displaynames are currently ambiguous within that room?
