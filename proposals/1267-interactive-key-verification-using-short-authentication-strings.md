# Interactive key verification using short authentication strings

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1SXmyjyNqClJ5bTHtwvp8tT1Db4pjlGVxfPQNdlQILqU/edit#) to Markdown.

## Background

Verification of device keys in Matrix currently consists of comparing 43-character strings, which is not user-friendly. There have been some proposals for changing the display format for the key from using the current base64 character set, such as using emoji or a word list, however doing so would still require long strings to be compared in order to compare all the bits of the key. However, by taking advantage of the fact that we have at our disposal a real-time messaging system, along with cryptographic wizardry, we can let the Matrix clients do most of the heavy lifting.

This proposal is heavily influenced by Phil Zimmerman’s ZRTP key agreement handshake. A key part of key agreement in ZRTP is the hash commitment: the party that begins the Diffie-Hellman key sharing sends a hash of their part of the Diffie-Hellman exchange, and does not send their part of the Diffie-Hellman exchange until they have received the other party’s part. Thus an attacker essentially only has one attempt to attack the Diffie-Hellman exchange, and hence we can verify fewer bits while still achieving a high degree of security: if we verify _n_ bits, then an attacker has a 1 in 2_<sup>_n_</sup>_ chance of success. For example, if we verify 40 bits, then an attacker has a 1 in 1,099,511,627,776 chance (or less than 1 in 10<sup>12</sup> chance) of success. A failed attack would result in a mismatched Short Authentication String, alerting users to the attack.

Related Riot-web issue: <https://github.com/vector-im/riot-web/issues/2142>

Proof-of-concept demo: <https://gitlab.com/uhoreg/matrix_key_verification> (has slight differences from this proposal)

MSC: <https://github.com/matrix-org/matrix-doc/issues/1267>

Note: 🚲: indicates bikeshedding opportunities in this document.


## Proposal

### Overview

Two devices that want to verify each other’s keys communicate with each other using [`to_device`](https://matrix.org/docs/spec/client_server/r0.3.0.html#send-to-device-sync) messages. The key verification process consists of two phases: 1) the key agreement phase (based on [ZRTP key agreement](https://tools.ietf.org/html/rfc6189#section-4.4.1)), and 2) the verification phase (using HMAC).


### Key verification steps

0. Alice and Bob decide to verify each others’ keys (this step describes how the users initiate the key verification process, and is non-normative. E.g. clients may display different interfaces)

   a. Alice and Bob establish a secure channel (such as meeting in-person) to perform the key verification. By “secure”, we require that an attacker cannot impersonate either party, but we do not require secrecy.

   b. Alice and Bob tell each other the device that they will use to perform the verification.

   c. Alice selects Bob’s device from the device list in her client and clicks the “Verify” button

1. Introduction

   a. Alice’s device ensures that it has a copy of Bob’s device key.

   b. Alice’s device sends Bob’s device a `to_device` message with the type set to “`m.key.verification.start`”, and indicating the key agreement, hash, and message authentication code, and short authentication string methods that the device supports.\
      Bob’s device, upon receipt of Alice’s `m.key.verification.start message`, selects a key agreement protocol, a hash algorithm, a message authentication code, and short authentication string methods out of the lists given in Alice’s message.

   c. Bob’s device ensures that it has a copy of Alice’s device key.

2. Key agreement (curve25519 method)

   a. Bob’s device creates an ephemeral Curve25519 key pair (_d<sub>_B_</sub>_,_Q<sub>_B_</sub>_), and calculates the hash (using the chosen hash algorithm) of the public key _Q<sub>_B_</sub>_.

   b. Bob’s device replies with a `to_device` message with type set to “`m.key.verification.accept`”, indicating the key agreement protocol, hash algorithm, message authentication code, short authentication code that it has selected, as well as the hash commitment. The hash commitment is the hash (using the selected hash algorithm) of the unpadded base64 representation of _Q<sub>_B_</sub>_, concatenated with the canonical JSON representation of the `content` of the `m.key.verification.start` message. The `content` of the `m.key.verification.start` message is included in the hash in order to prevent bid-down attacks.

   c. Upon receipt of the `m.key.verification.accept` message from Bob’s device, Alice’s device stores the `commitment` value for later use. Alice’s device creates an ephemeral Curve25519 key pair (_d<sub>_A_</sub>_,_Q<sub>_A_</sub>_), and replies with a `to_device` message with type set to “`m.key.verification.key`”, sending Alice’s public key _Q<sub>_At_</sub>_

   d. Upon receipt of the `m.key.verification.key` message from Alice’s device, Bob’s device replies with a `to_device` message with type set to `m.key.verification.key`, sending Bob’s public key _Q<sub>_B_</sub>_

   e. Upon receipt of the `m.key.verification.key` message from Bob’s device, Alice’s device checks that the `commitment` property from the Bob’s `m.key.verification.accept` message is the same as the expected value based on the value of the `key` property received in Bob’s `m.key.verification.key` and the content of Alice’s `m.key.verification.start` message.

   f. Alice’s and Bob’s devices perform an Elliptic-curve Diffie-Hellman (calculate the point (_x_,_y_)=_d<sub>_A_</sub>Q<sub>_B_</sub>_=_d<sub>_B_</sub>Q<sub>_A_</sub>_ and use _x_ as the result of the ECDH), using the result as the _shared secret_.

   g. Alice’s and Bob’s devices display a Short Authentication String to Alice and Bob, respectively, which is derived from the shared key using one of the following methods. If multiple Short Authentication String methods are available, clients should allow users to select a method.

    (Note: In all of the following HKDF is as defined in RFC 5869, and uses the previously agreed-on hash function as the hash function, the shared secret as the input keying material, no salt, and with the input parameter set to the concatenation of:
    
    - the string “MATRIX_KEY_VERIFICATION_SAS”,
    
    - the Matrix ID of the user who sent the `m.key.verification.start` message,
    
    - the device ID of the device that sent the `m.key.verification.start` message,
    
    - the Matrix ID of the user who sent the `m.key.verification.accept` message,
    
    - the device ID of the device that sent the `m.key.verification.accept` message, and
    
    - the transaction ID.
    
    We use HKDF rather than using the shared secret directly since the shared secret may not be uniformly distributed. It also allows for mixing in more information, such as the participants, in order to make attacks harder.)

   - `decimal`: generate five bytes by using HKDF. Take the first 13 bits and convert it to a decimal number (which will be a number between 0 and 8191 inclusive), and add 1000 (resulting in a number between 1000 and 9191 inclusive). Do the same with the second 13 bits, and the third 13 bits, giving three 4-digit numbers. In other words, if the five bytes are B<sub>0</sub>, B<sub>1</sub>, B<sub>2</sub>, B<sub>3</sub>, and B<sub>4</sub>, then the first number is (B<sub>0</sub> << 5 | B<sub>1</sub> >> 3) + 1000, the second number is ((B<sub>1</sub> & 0x7) << 10 | B<sub>2</sub> << 2 | B<sub>3</sub> >> 6) + 1000, and the third number is ((B<sub>3</sub> & 0x3f) << 7 | B<sub>4</sub> >> 1) + 1000. (This method of converting 13 bits at a time is used to avoid requiring 32-bit clients to do big-number arithmetic, and adding 1000 to the number avoids having clients to worry about properly zero-padding the number when displaying to the user.)\
     The three 4-digit numbers are displayed to the user either with dashes (or another appropriate separator) separating the three numbers, or with the three numbers on separate lines.

   - ~~`hex`: generate five bytes by using HKDF. Convert the five bytes to 10 hexadecimal digit, and display the hexadecimal digits as two groups of five digits.~~

   - `emoji`: generate six bytes by using HKDF. Split the first 42 bits into 7 groups of 6 bits, as one would do when creating a base64 encoding. For each group of 6 bits, look up the emoji from Appendix A corresponding to that number.

   - ~~`words.english`: 4 words are selected from the~~ [EFF’s second short word list](https://www.eff.org/files/2016/09/08/eff_short_wordlist_2_0.txt) ~~by ...~~

    h. Alice and Bob compare the Short Authentication Strings, and tell their devices whether they match or not

3) Verification (hkdf-hmac-sha256)

   a. Alice and Bob’s devices calculate the HMAC of their own device keys and a comma-separated, sorted list of the key IDs that they wish the other user to verify, where HMAC is defined in RFC 2104, with SHA-256 as the hash function. The key for the HMAC is different for each item and is calculated by generating 32 bytes (256 bits) using HKDF as defined in RFC 5869, using SHA-256 as the hash function,the shared secret as the input keying material, no salt, and with the input parameter set to the concatenation of:

      - the string “MATRIX\_KEY\_VERIFICATION\_MAC”,

      - the Matrix ID of the user whose key is being MAC-ed,

      - the device ID of the device sending the MAC,

      - the Matrix ID of the other user,

      - the device ID of the device receiving the MAC,

      - the transaction ID, and

      - the key ID of the key being MAC-ed, or the string “KEY\_IDS” if the item being MAC-ed is the list of key IDs.

    For example, if Alice is calculating the HMAC of her key with ID “ed25519:ABCDEFG”, then the input parameter for the HKDF will be “MATRIX\_KEY\_VERIFICATION\_MAC\@alice:example.comABCDEFG\@bob:example.comHIJKLMNtransactionided25519:ABCDEFG”. By using a different HMAC key for each item, an attacker who is able to guess the HMAC key for one item cannot use the same key to forge HMACs for other items.

   b. Alice’s device sends a `to_device` message to Bob’s device with type set to “`m.key.verification.mac`”, sending the MAC of Alice’s device keys and the MAC of her key IDs to be verified.

   c. Bob’s device sends a `to_device` message to Alice’s device with type set to `m.key.verification.mac`, sending the MAC of Bob’s device keys and the MAC of his key IDs to be verified.

   d. Upon receipt of Alice’s `m.key.verification.mac`, Bob’s device calculates the HMAC (as above) of its copies of Alice’s keys given in the message (as identified by their key ID), as well as the HMAC of the comma-separated, sorted list of the key IDs given in the message. Bob’s device compares these with the HMAC values given in the `m.key.verification.mac` message. If everything matches, then consider Alice’s device keys as verified.

   e. Upon receipt of Bob’s `m.key.verification.mac`, Alice’s device calculates the HMAC (as above) of its copies of Bob’s keys given in the message (as identified by their key ID), as well as the HMAC of the comma-separated, sorted list of the key IDs given in the message. Alice’s device compares these with the HMAC values given in the `m.key.verification.mac` message. If everything matches, then consider Bob’s device keys as verified.


### Error and exception handling

Different errors or exceptional conditions may occur at various points in the key verification process:

- Verification cancelled: If Alice or Bob cancels the key verification, then they should send a `m.key.verification.cancel` message

- Timeout: a transaction should only be active for a certain amount of time. Clients should time out a verification that does not complete within 5 minutes.

  - Both clients should expire a transaction ID _n_ minutes after the first time it sends/receives a message with that transaction ID and should inform the user that the key verification timed out, and should inform the other device by sending a `to_device` message with type set to `m.key.verification.cancel`

- Multiple verifications between two devices: any two devices may only have at most one key verification in flight at a time. If a device has two verifications in progress with the same device, then it should cancel both verifications.

- Unknown transaction ID: if a device receives any verification message with an unknown transaction ID (other than a `m.key.verification.start` or `m.key.verification.cancel`), it should send a `m.key.verification.cancel`.

- No common key sharing/hashing/hmac/SAS methods: If a device is unable to complete the verification because the devices are unable to find a common key sharing, hashing, hmac, or SAS method, then it should send a `m.key.verification.cancel` message

- Short Authentication Strings do not match: If a user tells their device that the SAS do not match, then it should send a `m.key.verification.cancel` message.

- Unexpected message: If a client receives a key verification message that it did not expect to (e.g. it receives an `m.key.verification.mac` when it expected an `m.key.verification.accept`), then it should send an `m.key.verification.cancel`.


### Message specs

#### `m.key.verification.start`

Sent by Alice to initiate an interactive key verification.

Properties: (🚲: some of the key names and value names can be tweaked)

- `method`: Must be “`m.sas.v1`” for interactive key verification.

- `from_device`: Alice’s device ID

- `transaction_id`: a string to identify the transaction. This string must be unique for the pair of users performing verification for the duration that the transaction is valid. Alice’s device should record this ID and use it in future messages in this transaction.

- `key_agreement_protocols`: an array of key agreement protocols that Alice’s client understands. Must include “`curve25519`”. Other methods may be defined in the future.

- `hashes`: an array of hashes that Alice’s client understands. Must include “`sha256`”. Other methods may be defined in the future.

- `message_authentication_codes`: an array of message authentication codes that Alice’s client understands. Must include “hkdf-`hmac-sha256`”. Other methods may be defined in the future.

- `short_authentication_string`: an array of short authentication string methods that Alice’s client (and Alice) understands. Must include “`decimal`”. This document also describes the “`emoji`” method. Other methods may be defined in the future.

#### `m.key.verification.accept`

Sent by Bob to accept a verification from a previously sent `m.key.verification.start` message.

Properties:

- `transaction_id`: the transaction ID from the `m.key.verification.start` message

- `key_agreement_protocol`: the key agreement protocol that Bob’s device has selected to use, out of the list proposed by Alice’s device

- `hash`: the hash algorithm that Bob’s device has selected to use, out of the list proposed by Alice’s device

- `message_authentication_code`: the message authentication code that Bob’s device has selected to use, out of the list proposed by Alice’s device

- `short_authentication_string`: an array of short authentication string methods that Bob’s client (and Bob) understands. Must be a subset of the list proposed by Alice’s device

- `commitment`: the hash (encoded as unpadded base64) of the concatenation of the device’s ephemeral public key (_Q<sub>_B_</sub>_, encoded as unpadded base64) and the canonical JSON representation of the `m.key.verification.start` message.

#### `m.key.verification.key`

Sent by both devices to send their ephemeral Curve25519 public key the other device.

Properties:

- `transaction_id`: the ID of the transaction that the message is part of

- `key`: The device’s ephemeral public key, as an unpadded base64 string

#### `m.key.verification.mac`

Sent by both devices to send the MAC of their device key to the other device.

Properties:

- `transaction_id`: the ID of the transaction that the message is part of

- `mac`: A map of key ID to the MAC of the key, as an unpadded base64 string, calculated using the MAC key

- `keys`: the MAC of the comma-separated, sorted list of key IDs given in the `mac` property, as an unpadded base64 string, calculated using the MAC key. For example, if the `mac` property gives MACs for the keys `ed25519:ABCDEFG` and `ed25519:HIJKLMN`, then this property will give the MAC of the string “`ed25519:ABCDEFG,ed25519:HIJKLMN`”.

#### `m.key.verification.cancel`

Sent by either party to cancel a key verification. Upon receiving an m.key.verification.cancel message, if the transaction ID refers to a current verification, then the device must cancel the verification and should inform the user of the reason.

Properties:

- `transaction_id`: the transaction ID of the verification to cancel

- `code`: machine-readable reason for cancelling. Possible reasons are:

  - “m.user” (the user cancelled the verification)

  - “m.timeout” (the verification process timed out)

  - “m.unknown\_transaction” (the device does not know about that transaction)

  - “m.unknown\_method” (the device can’t agree on a key agreement, hash, MAC, or SAS method)

  - “m.mismatched\_commitment” (the hash commitment did not match)

  - “m.mismatched\_sas” (the SAS did not match)

  - “m.unexpected\_message” (the device received an unexpected message)

  - “m.invalid\_message” (an invalid message was received)

- `reason`: human-readable reason for cancelling. This should only be used if the receiving client does not understand the code given in the `code` property.


## Tradeoffs

## Alternatives

### QR codes

Allow publishing/displaying keys as QR codes so that others can simply scan the code to verify a key. This would make verification very easy, but would require the ability to scan QR codes, so cannot be relied on for all situations. This should be proposed as a separate MSC and supported in addition to this proposal.


### Full-key verification

Allow publishing keys as a static file, for non-interactive verification. Something like how people publish PGP fingerprints. For example, users could publish such a file and sign it with PGP, so that users can take advantage of existing PGP trust to verify keys. This seems more like an “Advanced users” feature, but should probably be supported in some form. This should be proposed as a separate MSC and supported in addition to this proposal.


## Issues

## Conclusion

## Appendix A: emoji list

The emoji in this list were chosen to:

- be recognizable without colour

- be recognizable at small size (though, where possible, clients should show the emoji in a size larger than normal text size, to aid in recognition)

- be recognizable by most cultures

- be distinguishable from each other without using adjectives (e.g. hence only one face emoji)

- easily described in few words

- avoid symbols with negative connotations

- be likely to be similar enough on different platforms to be recognizable

Following the emoji is a short description that clients may present to users to help them when comparing emoji verbally. If clients present a description to the user, then they must use the descriptions listed here, or an appropriate translation into another language. Clients authors should collaborate to ensure that translations are consistent between clients.


0. 🐶 Dog

1. 🐱 Cat

2. 🦁 Lion

3. 🐎 Horse

4. 🦄 Unicorn

5. 🐷 Pig

6. 🐘 Elephant

7. 🐰 Rabbit

8. 🐼 Panda

9. 🐓 Rooster

10. 🐧 Penguin

11. 🐢 Turtle

12. 🐟 Fish

13. 🐙 Octopus

14. 🦋 Butterfly

15. 🌷 Flower

16. 🌳 Tree

17. 🌵 Cactus

18. 🍄 Mushroom

19. 🌏 Globe

20. 🌙 Moon

21. ☁️ Cloud

22. 🔥 Fire

23. 🍌 Banana

24. 🍎 Apple

25. 🍓 Strawberry

26. 🌽 Corn

27. 🍕 Pizza

28. 🎂 Cake

29. ❤️ Heart

30. 😀 Smiley

31. 🤖 Robot

32. 🎩 Hat

33. 👓 Glasses

34. 🔧 Spanner

35. 🎅 Santa

36. 👍 Thumbs Up

37. ☂️ Umbrella

38. ⌛ Hourglass

39. ⏰ Clock

40. 🎁 Gift

41. 💡 Light Bulb

42. 📕 Book

43. ✏️ Pencil

44. 📎 Paperclip

45. ✂️ Scissors

46. 🔒 Lock

47. 🔑 Key

48. 🔨 Hammer

49. ☎️ Telephone

50. 🏁 Flag

51. 🚂 Train

52. 🚲 Bicycle

53. ✈️ Aeroplane

54. 🚀 Rocket

55. 🏆 Trophy

56. ⚽ Ball

57. 🎸 Guitar

58. 🎺 Trumpet

59. 🔔 Bell

60. ⚓ Anchor

61. 🎧 Headphones

62. 📁 Folder

63. 📌 Pin

Rejected emoji:

64. 🎲 ~~Game Die~~

65. ~~👑 Crown~~

66. ~~🌞 Sun With Face~~

67. ~~🌟 Glowing Star~~

68. ~~🌮 Taco~~

69. ~~⚡ High Voltage~~

70. ~~🔋 Battery~~

71. ~~💧 Water Droplet~~

72. ~~🎵 Musical Note~~

73. ~~🏹 Bow and Arrow~~

74. ~~🍴 Fork and Knife~~

75. ~~🎨 Artist Palette~~

76. ~~🔍 Magnifying Glass~~

77. ~~⛰ Mountain~~

78. ~~✔ Check Mark~~

79. ~~☘ Shamrock~~

80. ~~♻ Recycling~~

81. ~~🐅 Tiger~~

82. ~~🐒 Monkey~~

83. ~~🦏 Rhinoceros~~

84. ~~🐭 Mouse~~

85. ~~🐊 Crocodile~~

86. ~~🐍 Snake~~

87. ~~⛵ Boat~~

88. ~~🔊 Speaker~~

89. ~~🥁 Drum~~

90. ~~🔦 Flashlight~~

91. ~~🌶 Pepper~~

92. ~~🥕 Carrot~~

93. ~~🍉 Watermelon~~

94. ~~🐮 Cow~~

95. ~~💎 Jewel~~

96. ~~🌈 Rainbow~~

97. ~~📷 Camera~~

98. ~~⌨ Keyboard~~

