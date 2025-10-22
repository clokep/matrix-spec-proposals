# Temporary mitigation for depth parameter abuse

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1I3fi2S-XnpO45qrpCsowZv8P8dHcNZ4fsBsbOW7KABI/edit#heading=h.fj95ykuss7s1) to Markdown.

### Problem:

Whilst we work on the longer-term solutions for <https://docs.google.com/document/d/16ofbjluy8ZKYL6nt7WLHG4GqSodJUWLUxHhI6xPEjr4> we need a band-aid solution to stop rooms being muted by malicious servers injecting events with MAXINT depth.


### Solution 1:

- We specify that the maximum value of today’s depth parameter as used in federation events is MAXINT (2^63 - 1), and that depth should be clamped rather than wrap at MAXINT.

- We reject inbound events with depth > MAXINT.

- We cap the depth of outbound events at MAXINT.

- Much later (during the roll-out of the non-bandaid solution) we clean up MAXINT values out of the depth column (or migrate it to something else).

Therefore we effectively stop using the depth value in the DB for rooms where the depth has reached its limit.  Instead, ordering will default through to the stream-ordering column for events which have the same topological-ordering (i.e. depth).

This is acceptable because the stream-ordering will largely be correct, and because we will be throwing away the depth data anyway when we deploy the proper solution (which is for servers to calculate event depth themselves rather than trust values presented by other servers).

Behaviour for unpatched servers:

- If a MAXINT depth is injected, users will not be able to speak in the room until upgraded to 0.28.1. (i.e. the original attack)

- The servers will therefore not be emitting events with depth > MAXINT.

Behaviour for patched servers:

- Depth will saturate in the DB at MAXINT, and servers will emit events down the CS API based on stream-ordering instead.

- This means that when backfilling, discontiguous chunks of events may be inserted in the wrong place (which is what depth was trying to fix all along), but this is an acceptable compromise for now relative to the room being entirely unusable.

- Events no longer get stuck at the end of the room, as ‘live’ events will have a higher stream-ordering.


### Solution 2 (rejected):

- We accept events with all depth parameters.

- We cap the depth of accepted events to be maxdepth + 100K.

- On launch, patched servers re-number the depth of any events > 2\*\*62 or so to be aligned with current maxdepth - avoiding MAXINT events getting stuck at the end of the room.

This was rejected because of the concern that having many different overlapping chunks of DAG with different depths could end up being a worse ordering experience than that of Solution 1. Whenever there’s a big jump in depth, servers which don’t get the memo may send sets of messages which get stuck significantly far behind and then lost when people try to sync or backfill - giving the appearance of messages being lost.

I’m still unsure that this is really going to be worse than Solution 1.  However, it’s harder to clear up from, and perhaps harder to reason about, and has more moving parts.


### Non-Solutions:

Solutions which **do not work**:

“Reject events whose depth is greater than your current max-depth + 1”.  This doesn’t work because if your server goes offline and misses some events, it will reject subsequent events that it receives for the room as their depth is too high.  The server could try to mitigate this by backfilling the missing events, but it’s quite possible that this backfill could take ages (if the server was offline for a longish time and is in busy rooms) or be impossible (if some of the events are no longer accessible).  We would rather that servers recover after a federation outage, and rapidly receive messages on the new chunk of DAG rather than be forced to try to backfill or resync by bootstrapping from another server.

