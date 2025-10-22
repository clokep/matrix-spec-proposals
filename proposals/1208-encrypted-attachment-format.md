# A Simpler Proposal

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1vZi2xGmWLQMANobe5IxaqxiFc4HhykZDNcu102xjZlQ/edit) to Markdown.

**This proposal has been implemented**

Replace every JSON string that would start with "mxc://" with a JSON object under a new JSON key. The new JSON key would be the old JSON key with "url" replaced with "file".

So:

    {
        …
        "url": "mxc://…"
        …;
        "thumbnail_url": "mxc://…",
        …
    }

Becomes:

    {
        …
        "file": {
            "url": "mxc://…",
            "mimetype": "video/mp4",
            "key": {
                "alg": "A256CTR",
                "ext": true,
                "k": "aWF6-32KGYaC3A_FEUCk1Bt0JA37zP0wrStgmdCaW-0",
                "key_ops": ["encrypt","decrypt"],
                "kty": "oct"
            },
            "iv": "w+sE15fzSc0AAAAAAAAAAA",
            "hashes": {
                "sha256": "fdSLu/YkRx3Wyh3KQabP3rd6+SFiKg5lsJZQHtkSAYA",
            }
        }
        …
        "thumbnail_file": {
            "url": "mxc://…",
            "mimetype": "image/png",
            "key": {
                "alg": "A256CTR",
                "ext": true,
                "k": "s3BY9u3aAXKz_c4ybpTAdIkmvAH4TkVai8ltZAgF1CY",
                "key_ops": ["encrypt","decrypt"],
                "kty": "oct"
            },
            "iv": "RmLM5+S+KclkByR+d6B8kQ",
            "hashes" {
                "sha256": "XjGwuGs9HDqN4/TeIDZfIQ5XP4Y0MituHPhAQdSLWSA",
            }
        },
        …
    }

Notes:

- We use AES-CTR to encrypt the content.

- The IV is a 128-bit initial CTR value; of this the top 64 bits are chosen randomly and the bottom 64 are set to zero, to avoid incompatibilities between AES-CTR impls.[^1]

- The event includes a hash of the ~~plaintext~~ ciphertext[^2]: this prevents the sender / recipient colluding with the server operator to change the file content, which would be possible even with aes-gcm since the ciphertext includes the gcm validation token which could be replaced too.

Pros:

- Works for all event types.

- Can be implemented as a pair of encrypt/decrypt library functions since a new key is generated each time and all the data needed from decryption is stored in one place.

- Existing clients won't try to view the encrypted content directly because the "mxc://" is in a different location in the JSON content.

- Means that encrypted attachments aren't specific to E2E messages.

- JWK is a standard format which is easy to implement using webcrypto in the browser since it is supported natively.

Cons:

- Requires updating the event schema for all existing message and event types since they can now contain JSON objects under "file" and "thumbnail_file" instead of the JSON strings under "url" and "thumbnail_url".

- For E2E messages we may need additional checks to ensure that the message doesn't contain unencrypted attachments.

- The event JSON may be a little bit bigger than some of the alternatives.

- The JWK format is a little bit redundant.


## Background

Normal attachments in matrix might look something like this:

    {
      "type": "m.room.message",
      "content": {
        "msgtype": "m.video",
        "body": "Some description of the attachment",
        "info": {
          "mimetype": "video/mp4", "h": 320, "w": 568, "duration": 4135,
          "thumbnail_info": {
            "mimetype": "image/jpeg", "h": 1080, "w": 1920, "size": 277825
          },
    
          "thumbnail_url": "mxc://matrix.org/DrPuqTDOdfRNKMpTHpYuEzeW"
        },
        "url": "mxc://matrix.org/eQdDikSCLDkzCNUBJzcjhcdQ"
      }
    }

We want to encrypt the attachment contents for end-to-end encryption. We are going to achieve this by encrypting the contents of the attachments with AES-GCM using a single use key before uploading. We will include the key within the event content along with the links to the encrypted data.


## Sender Behaviour

1. User clicks "Send thingy".

2. User selects files and the client reads the file into a Blob. Client generates thumbnails and reads those into Blobs.

3. Client generates an attachment encryption key.

4. Client generates an IV for each Blob it wants to upload.

5. Client encrypts the Blob using AES-CTR with the chosen key and IV.

6. Client uploads the Blobs to the matrix media repo and records the resulting mxc:// urls.

7. Client includes the attachment encryption key and the mxc urls in the plaintext of an encrypted matrix event.


## Receiver Behaviour

1. Client receives a Matrix event.

2. Client reads the attachment encryption key and the mxc:// urls from the plaintext of an encrypted matrix event.

3. Client downloads encrypted Blobs for the mxc:// urls from the media server.

4. Client determines the IV for each encrypted Blob.

5. Client decrypts the Blob using the given IV.

6. *WEB* Client uses the "window.URL.createObjectURL" to display the blob.


## Message Format Considerations

### Do we make a new URL format for encrypted things? "mxcs://" or "mxce://" or something?

We could encode all the encryption information in a new URL format rather than encoding it separately in the JSON. This would probably imply using a different key for each URL in the message, and might need more effort to unpick on a browser. Also mixes information about the encryption in with the information on where to download the data from.


### Do we need to include a cryptographic hash of the encrypted content in the event itself?

If we don't include a SHA-256 of the content then the sender of the attachment and the controller of the media repository could collude to provide different attachment content to different users.


### Are encrypted attachments E2E specific?

If they are specific to E2E then we could add the attachment key to the encrypted payload of the E2E event rather than to the message content.

Plaintext-Payload:

    {
       "attachment_key": {…}, // AES key
       "type": "m.room.message",
       "content": {…}, // Event content.
       … other e2e properties.
    }


### Picking a "msgtype"

We should pick a different "msgtype" for encrypted files so that existing clients which don't understand encryption will fallback to the "body" as normal. We should include the msgtype we would have used for a plaintext event somewhere in the body so that we can reuse the existing types. 

If the attachments are E2E specific then maybe we don't need to pick a different "msgtype"?

Alternatively if we change the format for URLs in the JSON either by changing the URL format or changing the keys that are currently JSON strings into JSON objects then maybe we don't need to change the "msgtype"?


### Metadata

We need to include the "info" metadata for the unencrypted file contents. It would be helpful if the metadata could be transformed to the same format used for unencrypted events so that fewer changes are needed in the client.


### The "url" parameter

The are server APIs in matrix that assume that attachments have a "url" key in their "content" object. If we want to allow these events in unencrypted rooms then they will need a "url" parameter at the top level. But if the events are only in encrypted rooms then those APIs are already broken.


## Question: Format to use for the AES-GCM key.

An AES-256 key is a 32 byte array. How do we transmit it as JSON?


### Option 1: JSON Web Key <https://tools.ietf.org/html/rfc7517>

Pros: Already supported natively by browsers.

Example:

    {
      "alg":"A256GCM",
      "ext":true,
      "k":"s3BY9u3aAXKz_c4ybpTAdIkmvAH4TkVai8ltZAgF1CY",
      "key_ops":["encrypt","decrypt"],
      "kty":"oct"
    }

(N.B. "ext" is a W3C addition <https://w3c.github.io/webcrypto/Overview.html#iana-section-jwk>.)


## Question: How to handle multiple URLs in the same event.

AES-GCM needs an IV. The IV needs to be different for every use of the same key, otherwise sadness follows. A single event can contain multiple urls: "url", "thumbnail_url", etc. So even though we are generating a new key for each event, that key may be used multiple times.


### Option A: Use the position of the URL in the JSON as the IV.

Hash the path to the JSON key so for the example the video uses sha256(`"content"."url"`) as the IV and the thumbnail uses sha256(`"content"."info"."thumbnail_url"`) as the IV.

We can't use the URL itself as the IV since we don't know what the media server will use.

Pros: Don't need to transmit the IVs for each URL.

Cons: Need to spec the path format, probably ``"content"."url"`` or similar.

Example:

    {
        "type": "m.room.message",
        "content": {
        "msgtype": "m.encrypted_file"
        "body": "Some description of the attachment"
        "key": { … }, // AES key
        "wrapped_content": {
          "msgtype": "m.video"
          "info": {
            "mimetype": "video/mp4", "h": 320, "w": 568, "duration": 4135,
            "thumbnail_info": {
              "mimetype": "image/jpeg", "h": 1080","w": 1920, "size": 277825
            },
            "thumbnail_url": "mxc://matrix.org/DrPuqTDOdfRNKMpTHpYuEzeW"
          },
          "url": "mxc://matrix.org/eQdDikSCLDkzCNUBJzcjhcdQ"
        }
      }
    }


### Option B: Use a random IV for each URL.

Pros:

Cons: Need to include the IV used for each URL separately.

Example:

    {
        "type": "m.room.message",
        "content": {
        "msgtype": "m.encrypted_file"
        "body": "Some description of the attachment",
        "key": { … }, // AES key
        "wrapped_content": {
          "msgtype": "m.video"
          "info": {
            "mimetype": "video/mp4", "h": 320, "w": 568, "duration": 4135,
            "thumbnail_info": {
              "mimetype": "image/jpeg", "h": 1080","w": 1920, "size": 277825
            },
            "thumbnail_url": {
              "url": "mxc://matrix.org/DrPuqTDOdfRNKMpTHpYuEzeW",
              "iv": "LOTSOFBASE64"
            }
          },
          "url": {
            "url": "mxc://matrix.org/eQdDikSCLDkzCNUBJzcjhcdQ"
            "iv": "MOREOFBASE64"
          }
        }
      }
    }


### Option C: Use a different key and IV for each URL.

Pros: Each URL can be processed independently in the sending and receiving clients.

Cons: Need to include the IV AND the Key for each URL == many JSONs.

Example:

    {
      "type": "m.room.message",
      "content": {
        "msgtype": "m.encrypted_file"
        "body": "Some description of the attachment",
        "wrapped_content": {
          "msgtype": "m.video"
          "info": {
            "mimetype": "video/mp4", "h": 320, "w": 568, "duration": 4135,
            "thumbnail_info": {
              "mimetype": "image/jpeg", "h": 1080","w": 1920, "size": 277825
            },
            "thumbnail_url": {
              "url": "mxc://matrix.org/DrPuqTDOdfRNKMpTHpYuEzeW",
              "iv": "LOTSOFBASE64"
              "key": { … } // AES key
            }
          },
          "url": {
            "url": "mxc://matrix.org/eQdDikSCLDkzCNUBJzcjhcdQ"
            "iv": "MOREOFBASE64"
            "key": { … } // A different AES key.
          }
        }
      }
    }


### Option D: Use a different key for each URL but use a fixed IV.

Use a fixed string like sha256("MATRIX") for the IV.

Pros: Each URL can be processed independently in the sending and receiving clients.

Cons: Need to include the Key for each URL == many JSONs.

Example:

    {
      "type": "m.room.message",
      "content": {
        "msgtype": "m.encrypted_file"
        "body": "Some description of the attachment",
        "wrapped_content": {
          "msgtype": "m.video"
          "info": {
            "mimetype": "video/mp4", "h": 320, "w": 568, "duration": 4135,
            "thumbnail_info": {
              "mimetype": "image/jpeg", "h": 1080","w": 1920, "size": 277825
            },
            "thumbnail_url": {
              "url": "mxc://matrix.org/DrPuqTDOdfRNKMpTHpYuEzeW",
              "key": { … } // AES key
            }
          },
          "url": {
             "url": "mxc://matrix.org/eQdDikSCLDkzCNUBJzcjhcdQ"
             "key": { … } // A different AES key.
          }
        }
      }
    }

[^1]: some impls treat the top 64 bits as a nonce and wrap the counter at 64-bit boundaries, some treat the whole thing as a 128-bit counter.
[^2]: In practice, https://github.com/matrix-org/browser-encrypt-attachment/blob/6c49b2cee356bebbec2b98d11ad813fdca879f38/index.js#L36 shows that the hash is of the cipher text. The reason for this seems to be that the ciphertext hash was already included to prevent the repo from serving malicious data to the client, but when we changed from AES-GCM to AES-CTR this was (handwavily) deemed sufficient to protect the content as per https://github.com/matrix-org/browser-encrypt-attachment/pull/2#issue-93206515.  In practice this causes problems for antivirus scanning, where we don’t know if we have been handed valid keys or not - at the least, the IV & keys should probably also be covered by this hash. 
