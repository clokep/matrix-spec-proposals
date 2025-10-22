# Media Limits API

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1fI4ZqQcyAyBEPMtS1MCZWpN84kEPdm9SDw6SVZsJvYY/edit) to Markdown.

Date: 4th May 2018

Owner: Half-Shot <<will@half-shot.uk>>

Based on (which includes WIP code): <https://github.com/matrix-org/matrix-doc/pull/1189>


## Premise

Often clients do not know the limits of the server they are using when uploading media. This API aims to get the limits of the media server (either the HS, or otherwise) and give the client more information about what can be sent in an upload. This might be file size limits, or content limits.

There are benefits to providing this information ahead of time:

- Mobile/metered client's will not waste extra requests trying to upload a file only to get it denied.

- Descriptive errors can be shown in the client UI when trying to upload disallowed files.

  - This could be done by the HS, but then you have to i10n the HS and oh boy will that make it complicated.

- Users are given advance knowledge of the limits of what can be uploaded.

  - The client is currently blind to the limits of the HS and can not offer any feedback to the user as to what the limits are, and only can make some vague assumptions once an upload has failed.

  - A good example of this is video/image compression, you'd currently need keep encoding new files until the upload passes unless you know the limits of the HS you are on.


## Scope

This proposal is to give one endpoint to give the imposed limits on uploads for the authenticated user. It does not modify the behaviour of /media/r0/upload.


## API - GET /media/r0/config

Clients MUST request this endpoint with authorisation.

It will give the limits of the server, except in the cases where the user may have their own limits applied. Those limits are left to the discretion of the server implementation, where a configuration or database may decide that a user or group of users might have different limits to the global limit. This is not specified in this spec proposal.

The server does not have to provide every key, and any omitted key should be treated as unlimited. Below is a list of keys we accept:

- "m.upload.size" - Maximum size in bytes of an upload.

Example body:

    {
        "m.upload.size": 1024 // limit is 1kb
    }


### Security Considerations

~~By providing this information, attackers can abuse this by uploading large files at the limit of the HS, since attackers will no longer have to guess the configured limit. However, this abuse should be tackled at the point of upload: Limiting # uploads or a storage quota.~~

- This attack does require you to be authed and expects that the endpoint isn’t rate limited, so to be honest I don’t see this as much of an issue for a spec, but an issue for the implementation.


### Shortcomings

- The client will have to regularly check the limits to see if they have changed and/or check every time a upload fails due to a limit issue.

* This doesn’t solve the case where even if the user can upload their massive file to their local server, it is completely useless for everyone else in the room because they can’t download it because their local servers have a lower limit.

  - \=> Should we be considering per-room limits; i.e. negotiating between the servers in the room what the actual usable file limit is within this room.

  - \=> This can be split out into a separate MSC though.

* Whatever, we don’t want servers to waste time downloading lots of data over federation if it’s too big for their content repo.  Therefore we might want to mandate avoiding downloading if the event metadata claims the file is too big, or the Content-Length header is too big.  This is just a hint to save bandwidth by not trying to download something which won’t fit.

  - Related: <https://github.com/vector-im/riot-web/issues/5943>

* We’re worried about creature feeping the API surface with lots of little random endpoints for config like this.

  - However, it belongs in /media because it’s media repo specific info and it’s quite possible that your media repo is entirely decoupled from your HS.

  - However, perhaps it should be called /config rather than /limits given this is really “hey, here’s a dict of useful info about how this server is configured” where we can bundle other stuff in future.

  - ...and we could then use the same pattern for /client/r0/config in order to tell clients how an HS is configured (e.g. for TURN endpoints etc).

  - Then, considering how we might want to do per-user quotas: this probably doesn’t belong in /sync or /client given the media repository may be decoupled from the homeserver.  It’s also feature-creeping this proposal, and can be added on somewhere else in future as a per-user quota feature; therefore: => let’s split this out into a future MSC.  (account\_data is an interesting place to put it because whilst we do support immutable data in account\_data (e.g. push rules), it’s not obvious at all how you actually configure this - would it be an admin API, would it be PUTing account\_data with sufficient privilege, or homeserver implementation specific config or what?  let’s punt it for now).


## Future Enhancements

Some additional use cases may be handled in a future edition of this API:

- What content is allowed to be uploaded (mime types).

- URL preview whitelist/blacklist ranges.

- Thumbnail sizes/types the server is willing to offer.


## Non-solutions

Supplying the limits as an error on a failed /upload attempt.

- This doesn’t allow the UI to update until it fails for the first time, and then we have to cache that result until it fails again, and so on. The point of the API is to allow clients to be proactive and not reactive.

Supplying the limits in /sync

- Changing the /sync format is non-trivial and media changes don’t really belong in an endpoint about syncing room and account\_data changes.

  - “It is data associated with one's account. That makes it account\_data?”

    - Account\_data is mutable, and so wouldn’t fit this value which isn’t mutable.The user has no control over this data.

      - I am wrong here, AC can be mutable. - H-S

    - This isn’t account data anyway as it could also be a global limit applied to all users which isn’t specific to one account. Specific limits to users are optional and whether a limit is applied to the user is not visible to the user.

  - “What is being changed in the /sync format and why is it non-trivial and who is all?”

    - The sync format has largely remained the same and a lot of clients depend on it remaining in the same format.

- Appservice users may have limits applied to their accounts, and they cannot fetch /sync at all.

- Syncs are quite an expensive operation and requiring a user (specifically bots) to sync to know their limits is rather silly.

Supplying the limits as part of a future global config endpoint

- The limits are very specific to the media section, and should be left independent so that if someone wanted to build a media server on top of the /\_matrix/media then they would not have to intercept a general /\_matrix/client/r0/config endpoint just for media changes.


## Notes

I have deliberately used the word server rather than homeserver in places because this implementation may also be implemented as part of a separate media server, for example Travis’s matrix-media-repo (<https://github.com/turt2live/matrix-media-repo>)

