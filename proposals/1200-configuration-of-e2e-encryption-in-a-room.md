# Configuration of E2E encryption in a room

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1SEPMhNh6ztcrrbkGRSayVQ23bd3cfMPkTgGL4kBS9Ps/edit#heading=h.e7hfigo2zcsj) to Markdown.

## Motivation

The UX is confusing if different users in the same room use different encryption settings - we want a “configure encryption in this room” option whose setting is shared across all clients in the room.


## Proposal

Add an `m.room.encryption` state event, with empty state\_key.

If there is no `m.room.encryption` event in a room, messages are sent in cleartext, as today.

If there is an `m.room.encryption` event, its content may have the following keys:

- `algorithm`: The messaging algorithm to be used for encryption of future events in this room (typically m.olm.v1.curve25519-aes-sha2 for now). If this key is empty or missing, messages are sent in cleartext.

- `algorithm_settings`: an object defining parameters for the messaging algorithm (eg, key rotation frequency). (We don’t have any yet.)


## Mitigating downgrade attacks

Bearing in mind that we cannot trust homeservers, we need to be wary of malicious servers constructing downgrade attacks. In particular we want to avoid the situation where a user believes a room to be encrypted, but his client is actually configured to send messages in the clear.

In general, a user will check if a room is encrypted before sending sensitive data; however there is a particular problem if the user checks that a room is encrypted, but on a later occasion it has magically become unencrypted - he may not check again.

We have considered the following attacks:

- The user’s homeserver serves the `m.room.encryption` event to one device, but withholds it from another. The user asserts that the room is encrypted on the first device, and then sends private data from the second device without checking.

- The `m.room.encryption` event is delivered as normal, but a server in the room later fabricates an `m.room.encryption` event downgrading the encryption level.

- The `m.room.encryption` event is delivered as normal; a malicious or compromised room administrator later sends an `m.room.encryption` event downgrading the encryption level.

A number of mitigation strategies were discussed:

- In the UI, make it obvious whether encryption is enabled in a room. This is a given, but bears reiterating. It will help the vigilant user but still runs the risk that a user will think a room is encrypted because it was encrypted last time he looked.

- Have clients remember encryption settings between sessions (ie, in localstorage for the web client). If the client observes an attempt to downgrade (or even just change) encryption settings, warn the user about it. This sacrifices some flexibility in favour of avoiding a number of attacks from remote users and homeservers. It does not help if a homeserver serves different configuration configs to different devices.

  - If we ever allow a client to accept changes to encryption config, we should make sure that we warn the user about it **before** the client changes config. There is otherwise a risk that an encryption downgrade will happen just as the user hits ”enter” on a sensitive message.

- If a client sees encrypted events in a room which is configured to be unencrypted, this suggests that the `m.room.encryption` event has been suppressed. We should warn the user about it before they send a message.

- Establish a chain of trust so that we can trace each change of `m.room.encryption` configuration back to the start of the room. This would allow us to distinguish between an admin legitimately choosing to lower the encryption settings, and a malicious homeserver attempting to inject events lowering the settings. (But only if we have verified the administrator’s device keys?) This would allow us to word the warning to the user accordingly.

