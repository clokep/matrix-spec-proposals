# Advertising support of experimental features in the CS API

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/10t3Ehz1JZWdDCSAS3SvxZZwb3cXYnJBoOPL4tcIKNYg/edit#heading=h.h8g8a1l2xtks) to Markdown.

MSC: <https://github.com/matrix-org/matrix-doc/issues/1497>


## Problem

We need to provide a means for servers to advertise support of experimental features such as Lazy Loading members ([MSC1227](https://github.com/matrix-org/matrix-doc/issues/1227)) whose support cannot trivially be determined by detecting a 404 from an unimplemented endpoint or equivalent.


## Context

Originally this proposal sought to let servers advertise support for optional modules in general at a given stable version of the spec, but we failed to get agreement on whether optional server-side modules should be a thing at all, or how to version them, so it got lobotomised into just handling the specific problem of negotiating capabilities for unstable features which have yet to be released in the spec, with the assumption that by the time they land in the spec they will no longer be optional. See the Earlier Proposals section below for the previous proposals.


## Simple solution

We implement a simple feature flag system to let servers indicate which experimental features they have available. This could look something like:

```http request
GET https://matrix.org/_matrix/client/versions
HTTP 200 OK

{
    "versions": ["r0.0.1", "r0.1.0", "r0.2.0", "r0.3.0", "r0.4.0"],
    "unstable_features": {
        “m.lazy_load_members”: true,
        “m.threading”: true
    }
}
```

The feature list has no meaning outside of the wild-west of feature experimentation which hasn’t yet hit the spec. The namespacing avoids collisions between different experiments, and could even include version numbers of different experiment dialects. The idea is that experiments would be ditched once they hit the spec. It all feels a little vendor-prefixy, but feels like the least worst problem right now.



# Earlier Proposals

## Problem

1. Historically we have depended on new features in the CS API being structured that a client can gracefully handle their absence on a server - e.g. by the API returning a 404, or by the server ignoring the client’s request in some way which the client can detect and gracefully fall back.\
   \
   However, the API for some features (e.g. lazy loading member support) do not lend themselves to this pattern. For instance, if the client tries to detect LL support by trying to set it in a filter and acting on the resulting error, the client is effectively having to implement a quirky domain-specific capability negotiation system, as it’ll have to parse the error to try to understand whether the request failed due to lack of LL or something else. Conversely, if the server instead ignored the LL parameter, the client would subtley break as it wouldn’t receive members as expected; and marking the responses as LL-enabled again amounts to a custom cap neg system.\
   \
   Therefore we believe it’d be useful to have a generic way for servers to advertise which optional modules of the spec they implement for a given version of the protocol.

2. This could also be useful for prototyping experimental full-stack features in general with the newer clients failing gracefully on servers which don’t support said features.

3. This could also be useful for easing development of new servers without having to stub out missing functionality, as well as supporting lighter weight server implementations.


## Anti-goal

The big concern in introducing this feature is that it could encourage XMPP-style fragmentation in the Matrix ecosystem, where client UX is unreliable due to the risk of one of the participating servers not implementing a given piece of functionality. For instance, discovering that E2E encryption is impossible in a given room because one of the servers hasn’t bothered to implement the E2E server APIs.

To address this, a key requirement in this API is that **only modules explicitly defined in the spec as optional can be advertised by this capabilities API.** As of the time of writing, the only module considered to be optional (not that it’s hit the spec yet) is Lazy Loading. Another candidate for optionality could be Presence.


## Proposal - now obsoleted by “Simpler solution” above

Extend /versions to advertise which optional modules are supported at a given version of the spec (including unstable). This is done by adding a new **modules** key, which is a dict that maps the name of optional modules (namespace as normal) to a list of the minimum API versions at which the server implements the given feature (if any). An empty list means that the module is explicitly not implemented. The listed versions must be taken from the **versions** key, but may include ‘unstable’ to describe module availability at the unstable prefix.

The client is expected to know how to interpret the compatibility of a given module at different versions. So if a module is announced as available at r0.4.0, but the server also supports r0.5.0 and the client knows about r0.5.0 and knows that the module API is compatible between r0.4.0 and r0.5.0, it should feel free to use it. However, if the client knows the API breaks at r2.0.0, and the server doesn’t explicitly list support for r2.0.0 in its **modules** response, then the client should consider it unsupported at r2.0.0.

In practice, this looks like:

|                                                                                                                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GET https\://matrix.org/\_matrix/client/versions HTTP 200 OK {    "versions": \["r0.0.1", "r0.1.0", "r0.2.0", "r0.3.0", "r0.4.0"], "modules": { "m.presence": \[], "m.lazy\_load\_members": \["r0.4.0"], "m.threading": \["unstable"] } } |
|                                                                                                                                                                                                                                              |

This means: “The presence module is not supported by this server”; “Lazy loading members is available only on APIs compatible with 0.4.0”; “threading is available only on the the unstable prefix”.

_Side-note: it looks to be a thinko that we return versions in this manner; given 0.4 is required to be backwards compatible with 0.3 etc, it should be sufficient to just say “versions”: \[“r0.4.0”] here. Perhaps the idea is to stop clients having to understand semver style semantics though and search for a literal string…?_


## Problems

- Do we still rely on /versions as a liveness check endpoint? If so, how about we switch to a /ping one instead?

- We could do with this for SS API too (e.g. advertising whether a given server has presence or threading support or whatever; would be nice if the API was the same shape. Would also need the SS API to be split into modules.


## Alternative proposal

TravisR posed an alternative proposal at <https://gist.github.com/turt2live/bceac29e778bfa7ec9e14db62deb178e>, where instead all explicit versions should be listed (no inference based on API compatibility), and any modules **must** implement the most recent advertised core version, in order to encourge servers to preserve their support for optional modules across version bumps.

This led to a debate on whether this is desirable or not: for instance, if a server has implemented LL at r0.4 but then adds r1.0 core, it is forced to either implement LL at r1.0 (which it might not want to do yet) or ditch LL at r0.4 (which would break clients depending on it). Matthew thinks it’s questionable to force server developers like this; Rich/Erik/Travis think that it’s acceptable.

There have also been proposals to require the module across all advertised versions of the API. However, this is too rigid, as it means that if a r0.4 server doesn’t implement a module but then adds r1.0 and includes the module, then it either has to implement the r0.4 version or drop r0.4 entirely.

