# AS traffic rate-limiting

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/14ygfhAMUrAa04YMHHl2P8_mxV3H2ntNq_-crmZizED0/edit?tab=t.0#heading=h.5ijqzesw2r2v) to Markdown.

**Note**: This option is currently in use by both many different bots and bridges, as well as Synapse.


### Problem scope

A homeserver admin should be able to specify whether they want to rate-limit traffic from individual application services and their users.


### Proposed solution

Whether this is specified in a config file or sent over a network endpoint, a new option should be added during application service registration that allow for rate-limit toggling and protocol definition. The option and possible values are defined as follows:

- `rate_limited` = `true|false` - Toggle whether users from an application service are rate limited or not.

  - The entire application service is rate-limited, rather than just a single user, as you could simply create more users on the other service.

