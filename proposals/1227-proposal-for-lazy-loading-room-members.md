## Proposal for lazy-loading room members to improve initial sync speed and client RAM usage.

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/11yn-mAkYll10RJpN0mkYEVqraTbU3U4eQx9MNrzqX1U/edit) to Markdown.

(MSC1227: <https://github.com/matrix-org/matrix-doc/issues/1227>)


### Problem:

The @matthew:matrix.org account has 214,199 room member events (out of 223,834 total state events) in its sync, and after an initial sync on Riot it has only 30,268 timeline events (spread over 1,458 rooms, so \~20 events of scrollback per room).

Therefore, \~85% of events (or more, if we lazy-loaded less timeline) are room memberships which we reference very infrequently: either when expanding/searching the MemberList, or to apply displayname/avatar to a handful of timeline events.


### Proposal:

We incrementally sync the membership data as needed.

- We add a filter which hides m.room.membership events unless they are required for rendering the timeline events in a given sync response. (This also avoids wasting bandwidth on syncing membership data for parted users).

  - When returning a /sync or /messages response, the server includes a state block (similar to that seen in an initial /sync) to provide the membership info about the senders of the events in the timeline segment being synced.

  - The server can go some way to avoid sending redundant data by opportunistically deduplicating member events, e.g. by tracking an in-memory cache of the last N user ids whose members it has sent on previous responses in the same pagination-token sequence.  It can assume that the client will be caching this state locally, so avoid re-sending it.

- We extend the sync response to include the server-side calculated name of rooms. (see <https://github.com/matrix-org/matrix-doc/issues/688>)

* We extend the /members API to let the user query which members are present in a given room (for populating MemberList), filtered based on membership state and as of a given sync token.

- We could also extend /members or /search to let the user search the membership list, and perhaps return which rooms a given member is in.  This is considered out of scope for this MSC however.

Assuming an average of 4 different members per 20 events, this will result in needing to sync: (223834-214199) + (1458 \* (20 + 4)) = 44K events in initial sync - so an improvement of **5.7x** in terms of login speedup and memory usage.  For more normal accounts the improvement is more like 2-3x (based on gathering stats from other folks’ Riots).

If we reduced the timeline initial load to one event (which is not unreasonable now we have the sync accumulator and equivalent) this reduces to 12.5K events - so a **20x** improvement

UX performance of the app should not be impacted at all, other than when expanding the MemberList for a room (or filtering it), which will now require extra server hits. (Other than Issues below).

Any lazy-loading approach also requires a way to query the list of members as of a given point in the sync stream, in order to correctly load the full member list in the background for offline usage whilst correctly synchronising it with changes subsequently also received via /sync. One way of thinking of this is that the client can request the members at a known point, and accumulate updates from /sync in the meantime. Once /members completes, the client merges the updates from /sync into the snapshot, and now has an up-to-date snapshot it can maintain from /sync going forwards.  For this, we extend the /members API to report room membership as of a given point.  

We also need a way to name rooms if we don’t know who’s in them - the solution to this is a room summary API proposed in [MSC688](https://github.com/matrix-org/matrix-doc/issues/688).


### Implementation proposal

1. We add a new room event filter parameter called lazy\_load\_members, which is a boolean that must be set to true if the server should lazy-send members to the client or not, using the behaviour outlined above.  It defaults to false.  Servers must reject non-boolean values as invalid. See <https://github.com/matrix-org/synapse/pull/2970> for an implementation

2. Another filter parameter is added called include\_redundant\_members, which is a boolean that defaults to false. By default the lazy\_load\_members setting deduplicates redundant members across the same series of /syncs.  However, if the client does want to receive each and every member on every /sync, it can turn include\_redundant\_members to true. Servers must reject non-boolean values as invalid. See <https://github.com/matrix-org/synapse/pull/3331> for an implementation.\
   \
   For the edge case of clients turning on lazy\_load\_members or turn off the include\_redundant\_members filter params as applied to a given room, they must perform a re-initialsync on the room in order to flush out the stale members state.

3. We extend filter support to /context using the same API as /messages - i.e. handing an inline JSON room event filter as the filter parameter.  This lets the lazy\_load\_members filter parameter to be passed to /context if you want the state from /context to be lazy-loaded. See <https://github.com/matrix-org/synapse/pull/3567> for an implementation.

4. ~~We don’t need to make any changes to the /messages API to support lazy loading as it never passes back state anyway (other than inline in the timeline).~~ Untrue; we need to include state events for users we stumble across for the first time whilst paginating backwards.\
   \
   We extend the /messages API to return lazy-loaded members state for the beginning of the event sequence returned in the new “state” key of the response (alongside “chunk”).  /messages upholds the same filter params for lazy-loading as elsewhere.

5. We extend the /members API to take:

- an at querystring parameter, which is the stream token ~~event\_id~~ at which we’re querying the /members state of the room. If the stream is not a valid point at which the user is allowed to view the room, the result returned is empty.

- membership and not\_membership querystring parameters, which behave like types and not\_types filter parameters but filter for the type of memberships we’re interested in.

  - XXX: it’s not clear how best to do this filtering; consistency with the rest of the API would demand a fullblown JSON filter.  But we don’t have one which can filter members based on their membership yet.  We could add one though?

This is implemented at <https://github.com/matrix-org/synapse/pull/3568>

6. We implement MSC688 - done at <https://github.com/matrix-org/synapse/pull/3574>


### Alternative Proposals

An alternative approach proposed by Erik has been to instead paginate the rooms in the sync response (i.e. RoomList).

- A naive implementation would require paginating in large chunks of /sync as the user scrolls their RoomList - an average of 170 events per room, based on the stats above.  Assuming 25 tiles per page of RoomList, this sounds like needing to sync in an average of 4,250 events for every page - which could easily jump up into the \~50K event range if some of those rooms are huge (e.g. freenode or HQ-style rooms).  This could take tens of seconds to load - but users expect scrolling and particularly filtering the RoomList to be instant in order for the app to feel snappy.  Syncing in the room memberships seems completely overkill when the only reason to sync the members at all is to calculate the name of the room. It would needs to be aware of LLP filtering and collapsed RoomSubLists in Riot.

- **However**, a more sophisticated implementation could return room summaries when paginating the RoomList, and be aware of sublists & filtering.

- The two approaches (lazy-load LeftPanel versus lazy-load RightPanel) are orthogonal - and we can do both in future.

An alternative approach proposed by jzk is to simply filter out all membership events, and then load ones in via an extended /members API when needed.  This has been rejected because of the additional round-trip time required to query /members, given this proposal is trying to speed up the experience when first viewing a room as much as possible.

An alternative approach proposed by mujx is to ditch membership events entirely, and instead have an option to include sender profile details (deduplicated presumably) on the events themselves.


### Tradeoffs

- This adds optional features which special-case membership events, and so optimises Matrix to some extent for instant messaging purposes.  However, given our mantra is to improve Matrix’s stability and scalability for IM purposes currently, this seems acceptable?


### Issues

- How do we handle peeking and /events? **Answer**: let’s ignore them for now and eventually replace them with /sync.

- How do we handle getting displaynames & avatars for:

  - RRs

  - typing notifs

  - tab-completing users

  * ...can we extend /context to return the necessary state events to describe a given user? or /search for tab-completion?

  * **Answer:** for RRs and typing notifs, the client could just query the /profile API. For tab-completing users, you really need to have the membership list already locally available so you can rapidly complete it, so you’d have to have preloaded it via /members.  This is the approach being taken in Riot.  Alternatively, in future we could extend /members or /search to let you search for a given member ID.

- E2E expects to know all the members in a given room to know who to encrypt for.

  - **Answer**: Either clients can turn off lazy-loading for E2E rooms, or they can refuse to let the user send messages an E2E room until they have synced the full member list (via /members).

- What on do we do about presence?

  - **Answer:** For now, clients would have to query the /profile API to display profile info about unknown users.  This can be improved in future.

- What do we do about naming rooms if we don’t know who’s in them?  **Answer**: [MSC688](https://github.com/matrix-org/matrix-doc/issues/688)

- What on do we do about disambiguating displaynames?  **Answer**: disambiguate based on the data that we have. In other words, if the room has 4 users in it called Matthew but the client (and thus the user) has only been told about 1 of them, it doesn’t need to disambiguate.

- What API do we use to actually display the full membership list for a room?  **Answer**: /members (see above).


### Other

Useful snippets for checking your account size in Riot:

    c=0; for (room of Object.values(mxMatrixClientPeg.matrixClient.store.rooms)) { c += Object.values(room.currentState.events).map(ev=>{return Object.keys(ev).length}).reduce((acc,cur)=>{return acc+cur}); }; stateCount=c;
    c=0; for (room of Object.values(mxMatrixClientPeg.matrixClient.store.rooms)) { c += [room.currentState.events['m.room.member']].map(ev=>{return Object.keys(ev).length}).reduce((acc,cur)=>{return acc+cur}); }; memberCount=c;
    c=0; for (room of Object.values(mxMatrixClientPeg.matrixClient.store.rooms)) { if (room.timeline) c += Object.keys(room.timeline).length; }; timelineCount=c;
    roomCount = Object.keys(mxMatrixClientPeg.matrixClient.store.rooms).length;
    console.log(`total state events: ${stateCount}`);
    console.log(`total member events: ${memberCount}`);
    console.log(`total timeline events: ${timelineCount}`);
    console.log(`total rooms: ${roomCount}`);
    console.log(`possible speedup factor: ${(stateCount + timelineCount) / ((stateCount-memberCount) + (roomCount*(1+4)))}x`);

