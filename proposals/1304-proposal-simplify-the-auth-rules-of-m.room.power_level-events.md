# Proposal to simplify the auth rules of m.room.power\_level events.

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1YuaCFH3RzBUIAjJWFMzKROMDlttoP94KIsyV_F_kfNs/edit#heading=h.8b2tmd2n0vhz) to Markdown.

## Problem

As per <https://github.com/matrix-org/matrix-doc/issues/1192>, the current rules for authing power\_level events as received over federation have three special cases (which are not currently spelt out clearly in <https://matrix.org/docs/spec/server_server/unstable.html#rules>):

1. the first power-level event is allowed regardless of the rules it asserts (rule 5a)

2. the creator of the room has PL 100

3. The default value of state\_default (i.e. the PL required for users to send events) is 0 rather than 50, if not overridden by the contents of a power\_level event.

Rule 3 means that if an attacker somehow manages to insert a m.room.power\_level event into a room ‘before’ the first m.room.power\_level, it’s possible to override that rule.  This is because a default state\_default of 0 means that any user can set state (and thus set a power\_level rule). Rule 1 means that the power\_level introduced could introduce arbitrary invalid thresholds.

This attack was demonstrated against #matrix:matrix.org on 2018-06-11, as a bug when this room was first created meant the initial sequence of state events in the room was insecure.  The initial m.room.join\_rules event preceded the initial m.room.power\_levels event, meaning any joined user could fork the DAG between the join\_rules and power\_levels event in order to insert their own rule.


## Proposed Solution

In order to simplify the auth rules whilst hardening them to this class of attack, we propose:

- Changing state\_default (the power level needed to send a state event) to be 50 rather than 0 in the absence of a m.room.power\_levels event.  This means that the only user able to set the first m.room.power\_levels event would be the creator of the room (who has PL 100).

- ~~Authing the first power\_levels event the same way as any other, rather than allowing it regardless, ensuring a malicious creator cannot create malformed power\_levels (e.g. setting thresholds above 100).~~

In practice, this means that the three rules above are simplified to be:

1. the first power-level event is allowed regardless of the rules it asserts (rule 5a)

2. the creator of a room has PL 100

3. the default value of state\_default is 50

Given any room without a power-levels event is inherently broken and vulnerable, we believe this change can be made without breaking any existing rooms.  Rooms created with an initial malformed power\_level event may break (due to enforcing auth rules on the first power\_level event), but we are not aware of any rooms which exist like this (or implementations which would create them), so consider it an acceptable risk.

**We would like to make this change and deploy it in Synapse asap to stop this sort of attack from ever being possible again (aiming to release Thursday 2018-06-14 13:00 GMT+1).**

