# Matrix client endpoints auto-discovery CS-KMX-1 Proposal

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1vF-uWlUYmf1Xo161m871H1upJbwiIPeikWGWzaE_lrU/edit#) to Markdown.

**This proposal is archived and remains public for historical purposes.**

**We no longer pursue its implementation in Matrix.**

**Further work takes place on The Grid protocol:**

**https\://gitlab.com/thegridprotocol/home#the-grid**


## Contact

This document was initially written by Max Dor who can be contacted on Matrix using [@max:kamax.io](https://matrix.to/#/@max:kamax.io)

A dedicated room has been created for IM-type of discussion:

> [#matrix-client-endpoint-autodiscover-proposal:kamax.io](https://matrix.to/#/#matrix-client-endpoint-autodiscover-proposal:kamax.io)

The room is not an alternative for comments that should be considered for this document.

No message in the room will be considered for integration in this proposal.

It is merely a place for people to collect feedback before adding comments to this proposal, or simply show their interest in this proposal and be updated for meaningful changes.


## Approval

As a client developer and/or Homeserver administrator, your approval is key for this proposal. Therefore, it would be very valuable for adoption if you could explicitly indicate if you approve of this proposal and to what extent by either (in preferred order):

- Adding a comment to the “Approval” header, stating who you are and/or which entity you represent. (prefered)

- Sending a message in the room listed in contact.

- Contacting the author directly.

Representatives that marked their full approval:

|                  |                                                                                                  |                                                                                                                   |
| ---------------- | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| **Name**         | **Representing**                                                                                 | **Source**                                                                                                        |
| Max Dor          | [Kamax Sàrl](https://www.kamax.io)[matrix-java-sdk](https://github.com/kamax-io/matrix-java-sdk) | [Comment](https://docs.google.com/document/d/1vF-uWlUYmf1Xo161m871H1upJbwiIPeikWGWzaE_lrU/edit?disco=AAAABoVtgKU) |
| Gergely Polonkai | [Matrix-glib-sdk](https://github.com/gergelypolonkai/matrix-glib-sdk)                            | [Comment](https://docs.google.com/document/d/1vF-uWlUYmf1Xo161m871H1upJbwiIPeikWGWzaE_lrU/edit?disco=AAAABoVtgKU) |
| Marcel Radzio    | [Morpheus](https://github.com/Nordgedanken/Morpheus)                                             | [Comment](https://docs.google.com/document/d/1vF-uWlUYmf1Xo161m871H1upJbwiIPeikWGWzaE_lrU/edit?disco=AAAABoVtgKU) |
| Alexey Rusakov   | [QmatrixClient](https://github.com/QMatrixClient)                                                | [Comment](https://docs.google.com/document/d/1vF-uWlUYmf1Xo161m871H1upJbwiIPeikWGWzaE_lrU/edit?disco=AAAABoVtgKU) |
| Harshad RJ       | [unplug](https://github.com/UprootLabs/unplug)                                                   | [Comment](https://docs.google.com/document/d/1vF-uWlUYmf1Xo161m871H1upJbwiIPeikWGWzaE_lrU/edit?disco=AAAABoVtgKU) |
| Arne             | [Palaver](https://github.com/MrCustomizer/palaver)                                               | [Matrix event](https://matrix.to/#/!fQxAyfvcUDMivbUqFX:kamax.io/$152019194214Tgcav:matrix.localtoast.de)          |


## Status

This proposal is not longer seeking review as this proposal offers a technical solution to the highlighted problem.

It exists in its own right and is independant from the broader community proposal available at <https://docs.google.com/document/d/1OdEj06qA7diURofyonIMgTR3fB_pWf12Txye41qd-U4>

This proposal will be documented in spec format at <https://kamax.io/matrix/api>

Projects that have or plan to implement/use it:

- [matrix-java-sdk](https://github.com/kamax-io/matrix-java-sdk) ([Issue](https://github.com/kamax-io/matrix-java-sdk/issues/23))

- [Palaver](https://github.com/MrCustomizer/palaver), using matrix-java-sdk for the backend ([Screencast](https://www.youtube.com/watch?v=PzlQOuC4_3g))

- [libqmatrixclient](https://github.com/QMatrixClient/libqmatrixclient) ([Issue](https://github.com/QMatrixClient/libqmatrixclient/issues/178))


## Overview

This proposal aims to solve the basic need of client to auto-discover the homeserver and Identity server endpoint URLs to simplify the login user experience via Matrix ID.

It will favor an implementation that add the smallest overhead for existing client and recommended infrastructures so the quickest adoption can be made.

Ease of management is a strong consideration. Relying on several mechanisms at once puts a burden to keep every mechanism up to date in case of change, and can lead to degraded user experience, or open vectors for attack or malicious usage.

Therefore, a single simple technology/mechanism will be considered.

This proposal does not aim to solve several problems. It aims to solve the problem in a manner that:

- Clients would ideally only have to add “wrapper” code and not change internal structures or existing flows.

- Server admins only need to publish information in one and one place only, ideally in a single static file.


### Related Resources

- Original issue: <https://github.com/matrix-org/matrix-doc/issues/433>

- Independant older proposal: <https://docs.google.com/document/d/1RHQ5DEA6_2IZ5m2UIysPf8CuYaup-NrincEbV4Ef3jE/edit>

- Original draft: <https://github.com/kamax-io/matrix-java-sdk/issues/23>

- Independant draft PR contribution in spec format which is not related to this proposal, but tries to solve this problem in a very similar manner: <https://github.com/matrix-org/matrix-doc/pull/1132>


## Problem to solve

At time of writing, if a user wants to log in to their Matrix homeserver, they need to enter their Home and Identity servers base URLs, or use the default setting of the client.

This is usually hard for users by today’s UX standards, who are used to only enter an identifier and password without having to enter their server address.

This is especially true as the direct “competition” for Matrix are proprietary/closed source protocols/networks where those values are set.

An auto-discovery mechanism is therefore needed to provide a way to auto-populate these configuration options so the client can achieve similar UX as mainstream applications.

Possible solutions

- .well-known \[[RFC 5785](https://tools.ietf.org/html/rfc5785)]

- DNS SRV record \[[RFC 2782](https://www.ietf.org/rfc/rfc2782.txt)]


## Solution to the problem

The .well-known mechanism will be used, providing JSON data informing where the Home and Identity servers can be reached.

Rationale:

- The Matrix protocol is currently HTTP based for clients. It will re-use existing code without introducing new requirements/libraries.

- The Matrix protocol is JSON based. It will re-use existing code without introducing new requirements/libraries.

- The flagship Riot/Web client (and all its forks/spin off) are not capable of doing DNS SRV lookups, as it runs in a browser. Well-known is available without any technical overhead.

- Well-known is designed to provide a namespace for application where arbitrary data can be served. It makes the process of delivering Home and Identity server URLs trivial while DNS SRV record only provides a way to return a single hostname and port per record, without a URL scheme or path.

- Well-known arbitrary data can also be used to provide client-specific data without any difficulty. A good use case would be to provide configuration for the Integration Manager of Riot.


## Technical context

### Domain discovery

A Matrix ID contains the Matrix domain which is authoritative for that user \[[1](https://matrix.org/speculator/spec/HEAD/intro.html#users)]. This domain is currently being used by the Federation lookup mechanism \[[2](https://matrix.org/speculator/spec/HEAD/server_server/unstable.html#resolving-server-names)].

The domain can contain the port used for Federation connections which should be different form the client port, as [per official recommendation](https://github.com/matrix-org/synapse/issues/2438).

**Consequence:** Only the hostname in the Matrix ID should be used for auto-discovery, the port should be ignored.


### Well-known URL

The Matrix protocol enforces or strongly push for TLS encryption at all levels as a minimum security baseline. To remain in the spirit of the protocol, HTTPS will be mandatory for this process.

Since the port optional present in the Matrix domain is only to be used for federation and this proposal aims to solve the auto-discovery protocol, there is no easy mechanism to provide a port.

But given the facts that:

- Matrix uses HTTPS everywhere

- Recommended setup uses a reverse proxy

- Recommended setup use TCP 443

it is very likely that a HTTPS service would be available on port 443 of the host.

Therefore, only relying on the hostname of the Matrix domain and using TCP 443 covers the vast majority of scenarios and remains in the scope of “adding the smallest overhead to recommended infrastructures”


## Proposed technical solution

### Well-known file format

    {
      "m.homeserver": {
    	"base_url": "https://hs.example.org:12345/with/prefix/path",
      },
      "m.identity_server": {
    	"base_url": "https://is.example.org:12345/with/prefix/path"
      },
      "im.vector.integrations": {
    	"ui_url": "https://dimension.example.org/riot",
    	"rest_url": "https://dimension.example.org/api/v1/scalar",
    	"widget_urls": [
      	  "https://dimension.example.org/widgets"
    	]
      }
    }

General principles:

- The content is a JSON object.

- File is encoded in UTF-8.

- Root level keys are namespaced, learning from past issues with the protocol. Official keys start with `m.`

- Extra custom keys can be added, using DNS-like namespacing.

#### `m.homeserver`

This namespace would contain all configurations related to the Homeserver.

It will contain the following keys:

`base_url`

> The URL that the client should use for connection to the Homeserver. This URL must be valid.
>
> A valid URL is defined as successfully querying the [/\_matrix/client/versions](https://matrix.org/speculator/spec/HEAD/client_server/unstable.html#get-matrix-client-versions) API endpoint appended to the provided URL and parsing valid data.

#### `m.identity_server`

This namespace would contain all configurations related to the Identity server.

It will contain the following keys:

`base_url`

> The URL that the client should use for connection to the Homeserver. This URL must be valid.
>
> A valid URL is defined as successfully querying the [/\_matrix/identity/api/v1](https://kamax.io/matrix/api/identity_service/unstable.html#get-matrix-identity-api-v1) API endpoint appended to the provided URL and parsing valid data. \[[Rationale](https://matrix.to/#/!vacOHsmWmLYbCoxrXL:kamax.io/$15197466461300Vyusi:kamax.io)]

#### `im.vector.integrations`

This is an example of custom configuration, using a DNS-like namespace. Content is arbitrary.

The example demonstrates how an integration manager would be configured.


### Autodiscovery flow

Autodiscovery happens at login time only, in order to provide values for homeserver and identity server endpoint URLs , if the user attempts to login with a Matrix ID without having explicitly given such URLs.

Considering the following special terms and their meaning:

- `IGNORE` - Behave like when this auto-discovery did not exist.

- `PROMPT` - Retrieve the specific piece of information from the user in a way which fits within the existing client UX, if the client is inclined to do so. Failure can take place instead if no good UX is possible at this point (criterias are up to the client).

- `FAIL_PROMPT` - Inform the user that auto-discovery failed due to invalid/empty data. `PROMPT` for the Homeserver URL as we shouldn’t block the user for a possible human error on the server side.

- `FAIL_ERROR` - Inform the user that auto-discovery did not return any usable URLs. Do not continue further with the current login process. At this point, we got valid data, but no HS is available to serve the client. No further guess should be attempted and the user should make a conscientious decision what to do next. This is to avoid social, phishing, MitM attacks or related.

Considering a user Bob with Matrix ID @bob:example.org:8443 that did not provide a Homeserver URL:

1. Extract the Matrix domain -> example.org:8443

2. Parse the hostname -> example.org

3. Make a HTTP request to <https://example.org/.well-known/matrix/client>

   1. If returned status code is 404, `IGNORE`.

   2. If returned status code is not 200, `FAIL_PROMPT`.

   3. If returned status code is 200 but content is empty, `FAIL_PROMPT`.

   4. If content is returned, parse it as a JSON object

      1. If the content cannot be parsed, `FAIL_PROMPT`.

   5. Extract the `m.homeserver - base_url` value.

      1. If not provided, `FAIL_PROMPT`.

   6. Then validate the value:

      1. Parse as URL. If not a valid URL, `FAIL_ERROR`

      2. Connect to the validation endpoint (documented above), parse and validate data. If any step fails, `FAIL_ERROR`.

      3. Else, the URL has been validated, use it as the base URL for the client connection.

   7. If the `m.identity_server` ****key is present, repeat the process f. for the ****`base_url` key. If `base_url` key is not present, `FAIL_ERROR`**.**

Rationale for making the Identity server section optional: Some clients require an Identity server URL, some do not. At this point, the client spec doesn't state if it is mandatory or not. This proposal is not trying to solve this point.


## Implementation validation

On the client side, this proposal has been implemented by:

- [matrix-java-sdk](https://github.com/kamax-io/matrix-java-sdk) project, including unit tests ([related branch](https://github.com/kamax-io/matrix-java-sdk/compare/max/api-autodiscovery#diff-a01ab0f932b8bfb8384905c3a56da5e0R81)).

- [matrix-send-n-receive-bot](https://github.com/kamax-io/matrix-send-n-leave-bot) as a simple use case, currently used for the mxisd 3PID invite test address.

On the identity server side, this proposal has been implemented by:

- [mxisd](https://github.com/kamax-io/mxisd), for the custom /matrix/identity/api/v1 endpoint ([related commit](https://github.com/kamax-io/mxisd/commit/7189a4b100790ca64b944ea4b47d58502fc82302)).


## Future enhancements

The following are out of scope of this proposal, but are important/closely related questions or areas of improvement arising from this proposal.


### Auto-discovery using 3PID

A follow-up question is what ID should be used for autodiscovering the CS/IS API endpoints.  The intention in Matrix is for users to be able to use the protocol without ever being aware of their MXID, and so it is highly desirable to let them log in using a 3PID (e.g. email address) as an identifier.

