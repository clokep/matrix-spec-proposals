# Megolm session export format

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1UjWpNMfof3ynFbEOtHWGmqxy_WrFZEojrGWUq_os0G8/edit) to Markdown.

## Background

<https://github.com/vector-im/riot-web/issues/2108>

We want to be able to export Megolm session keys from client storage, and import it later on the same or a different client, for a number of reasons:

- Backup in case of unexpected client failure

- Preserve keys in case of a forced logout due to corrupted state (eg the fix to <https://github.com/vector-im/riot-android/issues/799> is likely to require a re-login)

- Importing history to new devices

Since we'll have to support this for a while, we should try to define a sane, extensible format.

The encoded data is highly sensitive so we'll encrypt it with a passphrase from the user.

> Rationale: The reason we export the sender _claimed _keys is to let us do sender verification of the messages received in that megolm session, by checking the sender’s advertised signed device keys (published via / _matrix/client/unstable/keys/upload) to see whether their ed25519 used to sign their curve25519 key matches the curve25519 used to encrypt the matrix events within this session.
>
> The reason we export the forwarding _curve25519 _key _chain is so we can tell if the session data has been forwarded to us via devices we trust (having verified them), and so whether we trust the sender _claimed _ed25519 _key to even be accurate.  See <https://github.com/vector-im/riot-web/issues/2215#issuecomment-248353558> 


## Proposal

First encode all of the sessions to be backed up as a JSON object as follows:

    {
        "sessions":  [
            {
                "algorithm": "m.megolm.v1.aes-sha2",
                "sender _key": " <device curve25519 key>",
                "sender _claimed _keys": {
                    "ed25519": " <device ed25519 identity key>",
                },
                forwarding _curve25519 _key _chain:  [
                    <zero or more curve25519 keys for devices who fwded the session _key>
                ],
                "room _id": " <room id>", 
                "session _id": " <megolm session id>",
                "session _key": " <base64 session key>"
            },
            ...
        ]
    }

Then encrypt as follows:

1. Create 128 bit cryptorandom AES IV. Set bit 63 to zero[^1].

2. Create 128 bit cryptorandom salt.

3. Set number of rounds N=100,000.[^2]

4. Derive 256-bit AES-256 key K and 256-bit HMAC-SHA-256 key K':\
K || K' = PBKDF2(HMAC-SHA-512, passphrase, S, N, 512)

5. Encrypt the JSON with AES-256-CTR with K and IV.

6. Pack the file as follows:

   - 8-bit version (=1)

   - 128-bit salt

   - 128-bit AES IV

   - 32-bit big-endian round count N.

   - encrypted data

7. HMAC the whole lot with HMAC-SHA-256 with K', and append 256-bit HMAC.

(sadly AES-GCM isn't available on iOS so we can't just use that.)

Finally, base64-encode, and wrap with `"-----{BEGIN,END} MEGOLM SESSION DATA-----"`

[^1]: Some AES-CTR implementations treat (only) the bottom 64 bits as a counter, which wraps, in such a way to be incompatible with implementations which treat the whole thing as a counter. By setting bit 63 to zero, we ensure that we can encrypt at least 2^32*16 = 64G of data before hitting the wrap point and causing an incompatibility. 
[^2]: N=100000 gave a few hundred ms delay in Chrome on my laptop. We may need to experiment with different values to get acceptable performance on mobile platforms
