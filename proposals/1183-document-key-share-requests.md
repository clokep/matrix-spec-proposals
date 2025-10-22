# Events for sharing keys between devices

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1m4gQkcnJkxNuBmb5NoFCIadIY-DyqqNAS3lloE73BlQ) to Markdown.

Background: https://github.com/vector-im/riot-web/issues/2286#issuecomment-299532155 calls for the ability to request keys for megolm sessions from other devices, and for those devices to be able to share those keys even if they weren't the original senders of said sessions.

See https://docs.google.com/document/d/1USqQVhEEiuBQF9MmECHEyN6zy6BolTJSdTfytbTT_sY for example flows.

Proposal is to use m.room_key_request to_device events with 'request' and 'cancel' "actions", and m.forwarded_room_key to send the key.

## m.room_key_request: request

This is a request that another device send us the keys to a particular megolm session. It is sent unencrypted (currently to all of our own devices, but in future devices belonging to other users too).

Structure:

    {
        action: "request",
        requesting_device_id: "IRTLOEPWBG",
        request_id: "1495474790150.19",
        body: { 
            algorithm: "m.megolm.v1.aes-sha2",
            room_id: "!ccyWLVVIkBrDUESitt:fred.sw1v.org",
            sender_key: "RF3s+E7RkTQTGF2d8Deol0FkQvgII2aJDf3/Jp5mxVU",
            session_id: "6H8GWn+L6AcC3Eu+ItWxek8aP+5dp2mLQ9joIbxkniQ"
        }
    }

Where:
* 'action: "request"'' marks this as a request
* "requesting_device_id" is the device requesting the keys (duh)
* "request_id" is an id unique to this request (namespaced per sending user/device). (We should probably make this the same as the txnid in the sendToDevice request: in future we can make the server use that for identification instead and stop the client having to send it.)
* "algorithm" is the encryption algorithm of the session we want keys for. Always "m.megolm.v1.aes-sha2".
* "room_id", "sender_key" and "session_id" identify the session we want keys for. These might be specific to algorithm - this triplet is what we use in megolm to identify a session.
* "sender_key" is the curve25519 of the sender of the session - P in this case.

We do not include the 'event_id', because the request is not specific to one event.

## m.forwarded_room_key

This is used to share the room keys with a device that asked for them. It is similar to m.room_key; the differences are:
* There is no implication that the device sending an m.forwarded_room_key is the device which sends the megolm-encrypted messages - instead there is an explicit sender_key field.
* In megolm, the keys in an m.room_key are signed with the Ed25519 key for that session. This may not be possible when forwarding keys, so those in an m.forwarded_room_key are not signed in that way (and therefore use a slightly different format for the base64ed key blob).

Things are complicated here by the fact that room keys may be shared multiple times. Imagine Bob's device A originally creates a session with Alice's device B. Then Alice logs on on device C, and then device D. So the pattern of keyshares might be:

A -> B : m.room_key\
B -> C : m.forwarded_room_key\
C -> D : m.forwarded_room_key.


The structure of the event is:

	{
        algorithm: "m.megolm.v1.aes-sha2",
        room_id: "!ccyWLVVIkBrDUESitt:fred.sw1v.org",
        sender_key: "RF3s+E7RkTQTGF2d8Deol0FkQvgII2aJDf3/Jp5mxVU",
        sender_claimed_ed25519_key: "aj40p+aw64yPIdsxoog8jhPu9i7l7NcFRecuOQblE3Y",	
        session_id: "6H8GWn+L6AcC3Eu+ItWxek8aP+5dp2mLQ9joIbxkniQ",
        session_key: "AQAAAABWr88+qHNpEDjCU0ExPTuzv268mBBe/...",
        chain_index: 123,
        forwarding_curve25519_key_chain: [
            "hPQNcabIABgGnx3/ACv/jmMmiQHoeFfuLB17tzWp6Hw"
        ],
    }

where:
* "algorithm", "room_id", "sender_key", "session_id" identify the session this is the key for. "sender key" is the curve25519 key of device A.
* "sender_claimed_ed25519_key" is the ed25519 key of the original sender (A in the above example). It is 'claimed' because B has no way to tell that the original room_key actually came from a device with key A unless they have done device verification.
  * Sidebar: some clarification from vdH in Internal on this:\
\
the device key advertisements (i.e. keys published by REST) are signed by the ed25519 key and show that the owner of the ed25519 key lays claim to the curve25519 key. The Olm messages are constructed with the curve25519 key, and the claim of the ed25519 key therein shows that the owner of the curve25519 key claims ownership of the ed25519 key.\
\
you have to put both parts together to determine that the device you have verified is actually the device that sent the Olm message in question

* "session_key" is the megolm key (in "export" format, ie without the ed25519 signature)
* "chain_index" is the point in the megolm ratchet chain which "session_key" corresponds to (though this is also embedded in "session_key", and is ignored by the recipient, so I'm not sure what the point of it was).
* "forwarding_curve25519_key_chain" starts out empty, but each time this key is forwarded to another device, the previous sender in the chain is added to the end of the list. So in the message B->C it is empty, but in the message C->D it contains B's curve25519 key. In order for D to believe that the session came from A,  D must trust the direct sender C and every entry in this chain. (In practice this isn't implemented in riot-web currently: we never show messages decrypted via a keyshare as 'verified'.)

## m.room_key_request: cancel_request

Once the requesting device receives the keys it was after, it sends a cancellation to everyone it previously sent the request to:

Structure:

	{
        action: "cancel_request",
        requesting_device_id: "IRTLOEPWBG",
        request_id: "1495474790150.19"
	}

Anyone who hasn't yet processed the corresponding request can remove it from their queue.

