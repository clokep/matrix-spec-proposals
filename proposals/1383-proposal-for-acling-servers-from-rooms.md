# Proposal for ACLing servers from rooms

> [!NOTE]
> This was converted from the [Google Docs](https://docs.google.com/document/d/1aiuROf1__7ZFkJvDdAZQfBNxyzjYd-ijiRAcHJYqJCM/edit#heading=h.t1ebd56v2ae6) to Markdown.

## Problem

We currently have no way to stop a malicious or untrusted server from participating in a room. In addition to protection from attacks, this is a highly requested feature by corporate users, closed communities, and room moderators.


## Proposal

Define an m.room.server_acl event, which allows the ops of a room to blacklist (and whitelist) individual servers. This provides an ACL which would apply to the following federation APIs:

- `/federation/v1/send` (operating at the level of individual PDUs)

- `/federation/v1/make_{join,leave}/<room_id>`

- `/federation/v1/send_{join,leave}` (noting that the important room_id is in the body, and the one in the URI is ignored)

- `/federation/v1/invite` (again, room_id in body)

- ~~`/federation/v1/exchange_third_party_invite`~~ (leaving this one out for now pending clarity on how it's meant to work (cf [matrix-doc#1366](https://github.com/matrix-org/matrix-doc/issues/1366)))

- `/federation/v1/state/<room_id>`

- `/federation/v1/state_ids/<room_id>`

- `/federation/v1/backfill/<room_id>`

- `/federation/v1/event_auth/<room_id>`

- `/federation/v1/query_auth/<room_id>`

- `/federation/v1/get_missing_events/<room_id>`

This event has already been implemented in Synapse as of 0.32.0rc1 as an expedited security feature (this MSC having already passed reviewed by the core spec team).

This can also be used to make “unfederatable” rooms, where access to the room is locked down to a given list of servers, as per <https://github.com/matrix-org/matrix-doc/issues/709>.

In practice, this would look something like:

```json
{
  "sender": "@admin:somewhere.com",
  "type": "m.room.server_acl",
  "state_key": "",
  "content": {
    "deny": [
      "*.example.com",
      "example.com",
      "evil.com"
    ],
    "allow": [
      "*"
    ],
    "allow_ip_literals": false
  },
  "room_id": "!QtykxKocfZaZOUrTwp:matrix.org"
}
```

For each request to one of the above APIs, we check the current server ACL and apply the following rules:

- if there is no server_acl event, allow.

- if the server name is an IP (v4 or v6) literal, and `allow_ip_literals` is present and `false`, deny.[^1]

- if there is a matching entry in 'deny', deny.

- if there is a matching entry in 'allow', allow.

- otherwise, deny.

If the action is denied, the server responds with an M_FORBIDDEN errcode.

The lists in 'allow' and 'deny' follow the following rules:

- An absent key, or a value which is not a list, is equivalent to an empty list. (so: an absent 'allow' key is equivalent to `'allow: []'`, so no other servers will be allowed at all.)

- Entries in the list which are not strings are ignored.

- Each entry in the list is considered as a glob supporting * and ? wildcarding, and is matched against the calling server_name, **excluding** any explicit port. Examples:

  - 'evil.com' matches 'evil.com', 'evil.com:8443' and 'evil.com:8448' but not 'bad.evil.com'

  - '*.example.com' matches 'bad.example.com' and 'good.example.com' but not 'example.com'.

  - '*example.com' matches 'example.com' and 'goodexample.com' and 'awesome.example.com'

In practice, a typical room will have an explicit `allow: [ "*" ]`.


## Unsupported features

You cannot specify a port in the pattern: it's not obvious how we distinguish between a pattern meant to match a port vs one meant to match IPv6 literals in a way that doesn't give surprising results.

We don’t support CIDR notation for ACLing numeric IP domains as we do not wish to encourage use of numeric IPs to identify servers; instead we have the blanket `allow_ip_literals` setting to cover banning them.


## Advantages

- Limits the participation of the malicious server in a very direct manner.

- Is not blocked behind state resolution or authentication work.

- Once malicious servers are banned, they cannot interact with the room directly to try to evade the ban.

- If we are happy to treat server_acls as a generic "state" event which anyone with PL50 can send, this work can be done without a room or federation version bump.


## Potential problems

- Any server which doesn’t honour the new server_acl event may leak events from an ACL’d server into the room, meaning that room admins will need to keep the server_acl event updated, and block any servers not updated to handle it.

[^1]: An absent key, a value of zero, the empty string, the empty list, etc, all count as true.
