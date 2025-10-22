# Device List Update Stream

> [!NOTE]
> This was converted from the [Google Docs](https://docs.google.com/document/d/1fNBZUeMlp0fn0en5bCji5fn6mSvj48UylWfGKrk8ZIw/edit#heading=h.j3k62x61k895) to Markdown.

A proposal for a more reliable way of keeping clients up to date with the device list of remote users for end to end encryption.

This should fix [riot-web/#2305](https://github.com/vector-im/riot-web/issues/2305)


## Requirements

The client needs to know an up to date list of devices for all users in a room when sending an encrypted message.

It is assumed that the user’s server has the up to date device lists for users in the rooms and receives updates for those lists.

Ideally we want clients to:

- be able to reliably cache the device lists locally, rather than having to poll the server; this would require the server to inform the client that there were changes for invalidation

- be able to quickly alert the user when a new device has been added by a user in a room

It may be useful for clients to:

- to be able to store the device lists across initial sync, i.e. support Riot web storing the device lists in localstorage so that it doesn’t need to fetch the full list when the user refreshes (or otherwise forces an initial /sync)

- not have to store device lists for all users at all times, e.g. clients don’t need to fetch the full device list at initial start up, or can throw away device lists for old conversations

- not have the full device lists given to them in /sync, as the information may not be useful for the client and initial /sync is big enough as it is

## Proposal

The basic idea is that the /sync will return a list of user IDs that have had their device lists updated. This then allows the client to mark the device lists associated with those users as outdated, and ensure that the updated lists are fetched before any new messages are sent to rooms which include those users. It is up to the client to decide whether they want to fetch those users’ lists immediately or defer until later, e.g. when it is about to send a message or when the user looks at the room again, etc.

~~A separate list can be returned, indicating the users whose device lists have had a change that should be notified immediately to the user (e.g. a user added a new device).~~

The /sync response would look something like:

```
GET /sync

200 OK
{
    "device_lists": {
        "changed": ["@foo:bar.com", … ],
        ~~"important_change": ["@bob:example.com", …]~~
    },
    …
}
```

When fetching the device lists for those users the sync token should be passed to the request to fetch the device lists. This ensures that an up to date list is returned by the server (this is particularly important when the local HS is clustered).

```
POST /keys/query

200 OK
{
    token: ...,
    device_keys: { ... }
}
```

_Alternative: we could make sync return a different token in the device_lists section and pass that to the query key API_

Using this API can be a little bit fiddly, especially if a user’s device list is invalidated while a request for their device list is in progress. If that happens the client must re-request the device list with the new token. See appendix below.

To support the use case where Riot web stores the device lists separately across refreshes (i.e. initial /sync’s) a new API can be added that returns the changes between two tokens:

```
GET /keys/changes?from=...&to=...

200 OK
{
    "changed": ["@foo:bar.com", … ],
    ~~"important_change": ["@bob:example.com", …]~~
}
```

Where the `from` parameter would be the last sync token of the previous session, and `to` would be the sync token returned by the initial sync.

_Alternative: We could also add a parameter to the initial /sync where a client would specify the previous sync token, and the invalidations would be returned as in an incremental sync._

### Conclusion

Advantages:

- Gives a large amount of flexibility to the client about when it fetches the device lists, and which device lists it keeps around and when.

Disadvantages:

- More complicated than simply returning the device list updates in /sync

- Potential for subtle bugs, especially if not correctly passing the tokens to the device query APIs, or not re-requesting devices when they get invalidated while currently fetching the keys.

## Appendix - Common flows

### Startup

1. Client calls /sync (without a token).

2. Gets sync response, stores token returned as current token

3. Either:

   a. mark all users’ device lists as out of date

   b. or if the client has saved the device list from a previous session, follow the steps for fetching device lists below but instead use the `/keys/changes` API

4. Optionally fetch all outdated device lists following the steps below.


### Incremental syncs

1. Update the current token stored with the token returned by incremental syncs

2. For each user ID in the device_lists section, mark their device lists as “outdated”

3. Optionally fetch outdated device lists as per below


### Fetching Device Lists

1. Mark the user’s device list as “pending”

2. Request device list while supplying the current token

3. When a response is received, if the user’s device list is marked as:

   1. pending: mark the user’s device list as up to date

   2. outdated: the user’s device list has been invalidated again, go back to step 1.

## Update 3 Aug 2017

Turns out we still haven't fixed this:

- Alice and Bob share an e2e room; Bob tracks Alice's devices

- Bob leaves the room, so stops getting updates

- Alice adds a new device

- Alice and Bob start sharing a room again

- Bob has an out of date list of Alice's devices

Suggestion is to apply two fixes to both the /sync and /keys/changes APIs.

1. Add a new field `left`. When Bob and Alice stop sharing any rooms, Bob's server puts Alice's user id in this field, so that the client knows it will no longer receive updates:

    ```
    GET /sync

    200 OK
    {
        "device_lists": {
            "changed": [ … ],
            "left": ["@alice:matrix.org", … ],
        },
        …
    }
    ```

2. When Alice rejoins a room that Bob is in (or vice versa), Bob's server notes that (a) Alice they now share a room and (b) they did not share a room before, and adds Alice's user to the 'changed' list.


## Update 10 July 2018

I (Matthew) can’t find anywhere where we’ve actually documented the m.device_list_update EDU which is used to push device list information over federation between servers. So here’s my attempt at summarising it based on reverse engineering:

- <https://github.com/matrix-org/synapse/pull/1857/files>

- <https://github.com/matrix-org/synapse/pull/1963/files>

- <https://github.com/matrix-org/synapse/pull/1964/files>

- and <https://github.com/matrix-org/sytest/blob/develop/tests/50federation/40devicelists.pl>

The idea seems to be that:

- As users update their device lists, their servers send m.device_list_update EDUs to all the servers whose users share a room with that user.

- Each EDU describes a single device update (i.e. the data and keys for a given device being added, changed or deleted)

- Each EDU has a stream_id, which is an arbitrary unique ID (for a given user_id) to identify the particular update, which is used to let servers know if they have missed any EDUs.

- Each EDU may have one or more prev_ids, which identify the previous EDUs which the server must already be aware of in order for this EDU to make sense.

- If the receiving server sees a prev_id it doesn’t recognise, it should instead grab a fresh copy of the device list via /keys/query over federation, and then start incrementally updating it with the update EDUs as they arrive.

- Servers should persist the latest device data gathered for a given remote device in their DB, so they don’t have to requery after getting restarted.

Is there a DoS vector where you deliberately send missing prev_ids to trigger calls to /keys/query?

```json5
{
  "edu_type": "m.device_list_update",
  "content": {
    // the user sending the update
    "user_id": "@matthew:matrix.org",

    // the string ID of the device whose data has changed
    "device_id": "KONWLQRIIC",

    // optional: the human-readable label of the device. Will be absent if the device has no display name.
    "device_display_name": "Mobile",

    // a unique ID sent by the server for this update. must be unique for a given (id, user_id) tuple.
    "stream_id": 6,

    // the ID(s) this update is relative to.
    // If the receiving server doesn't recognise the IDs (or they are missing) it must resync the keys by querying /user/keys/query over federation.
    // XXX: what does it actually mean to have multiple prev_ids here? That the update depends on both or either of the prevs to be known?
    "prev_id": [ 5 ],

    // optional: whether we are notifying that this device has just been deleted.
    // implemented in https://github.com/matrix-org/synapse/pull/3520
    "deleted": false,

    // optional: will be absent if the device has no keys.
    // XXX: this is a bit of a misnomer, as the contents is general device data, not just keys
    // the current data we have about this device, expressed in a similar format
    // to that you'd get if querying /keys/query.
    // The receiving server should maintain a cache of this contents for a given device
    // e.g. synapse stores it in the device_lists_remote_cache table.
    "keys": {
      "keys": {
        "ed25519:KONWLQRIIC": "L8EhgTWwLoh1CwBR7RT5HEUUyOtRyXEZdCrk3GPu8zc",
        "curve25519:KONWLQRIIC": "nQDEzkZO/2CoURfToNMfllJDRj5EH92hk9KMOFvw0BI"
      },
      "algorithms": [
        "m.olm.v1.curve25519-aes-sha2",
        "m.megolm.v1.aes-sha2"
      ],
      "signatures": {
        "@matthew:matrix.org": {
          "ed25519:KONWLQRIIC": "NpFthShKigsF78fUjaQ6+e2mvzELCt+U3XHFgS7lv02xAJRdxMaTn1+L3O54GQeHbN584XNVQuObXppZLsQ6BQ"
        }
      },
      "user_id": "@matthew:matrix.org",
      "device_id": "KONWLQRIIC"
    }
  }
}
```
