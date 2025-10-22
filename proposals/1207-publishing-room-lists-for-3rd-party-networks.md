# Public Room List with Third Party Networks

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/12mVuOT7Qoa49L_PQAPjavoK9c2nalYEFOHxJOmH5j-w/edit) to Markdown.

## Requirements

The Riot web app has a number of options for listing rooms─some of which are done as client side hacks─which ideally should be supported server side.

The main source of rooms to list are:

- Rooms explicitly published by users

- Public (portal) rooms on third party networks, e.g. Freenode IRC rooms (that aren’t secret), that run on the local home server.

- The above from remote home servers

(_Note:_ These sources are not necessarily disjoint, e.g. a room may be both a published and public third party room)

By default Riot displays only locally published rooms, but supports displaying (and searching in) a list of rooms from any combination of sources.

Riot always wants to display information for each third party portal room irrespective of whether the user was searching in the published or bridged room lists. Other apps may also want to display all bridging information for rooms, not just portals

For third party networks that support dynamic joining the API should support listing and searching rooms that have yet to be bridged.

## Proposed Changes

The clear separation between rooms published by Matrix users and those published by bridges suggest that both the API and implementation should respect that division. This leads to the suggestion of maintaining separate lists for user vs AS published rooms.

There are two possible options for allowing the AS to publish rooms:

1. Have the home server keep the list of published rooms, with the AS adding and removing rooms when their published status changes.

2. Have the home server query the AS for the list whenever it needs it.

Option 1 allows the home server to easily and efficiently perform queries based on whatever the client asks for, while to do so with option 2 would require aggressive caching on the HS. The second option, however, more easily supports bridging public lists from the third party networks, e.g. the LIST command in IRC, as they often don’t let you receive updates on changes to the list.

An important concern when it comes to caching is to ensure that rooms can be quickly unpublished when they are on the remote network (e.g. if an IRC room changes to \`+s\`), as leaking the existence of those rooms is something we really wish to avoid. This means that option 2 would require an API that the AS can hit on the HS to invalidate its cache.
