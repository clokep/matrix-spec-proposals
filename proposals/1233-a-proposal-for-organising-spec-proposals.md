# A Proposal for organising Spec Proposals

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1wLln7da12l0H5YgAh5xM2TVE7VsTjXzhEwVh3sRBMCk/edit#) to Markdown.

April 26th 2018


### Problem:

Nobody knows where our spec proposals live (including us) or what state they’re in.  We want to make it easier for spec contributors to contribute, and not lose our stuff.


### Solution:

We want to track for each proposal:

- A well-defined ID (but let’s not call it an RFC number otherwise it’ll clash with IETF etc); plus we don’t want it to look like a XEP.  Perhaps let’s call it a Prop? (e.g. Prop 1234 or something?). Or an MSC? (matrix spec change; rhymes with rfc? - the word ‘change’ makes it clear that we’re updating the spec rather than bolting stuff onto it)

- The google doc (or equivalent) link for the proposal

  - Ideally prior proposal docs as we often end up with many of them as the proposal gets refined

- The author (the entity or entities responsible for the majority of the content; can be a company or a person. e.g. Matrix.org, Kamax.io, Half-Shot, Will Hunt…)

- The shepherd (the person responsible for steering it through review and getting consensus; typically someone on the core team)

- Creation date

  - Ideally: Last modified date (which could be fun to determine algorithmically…)

    - Last modified date on github takes comments thread into account

- Status (deliberately avoiding specifying a full governance lifecycle for these things at this point, to avoid creature feeping the website)

  - Proposal WIP

  - Proposal Ready for Review

  - Proposal In Review

  - Proposal Passed Review

  - Spec PR Ready for Review   ← not tags, but PR review stats derived from metadata

  - Spec PR In Review

  - Merged (i.e. Spec PR Passed Review and got merged)

  - Abandoned

  - Obsolete(?)

  - Rejected

  - Stalled

- Associated PRs (so we can keep a rough idea of what’s actually been done)

  - Good point.  We should mandate at least one PR to show an implementation of the proposal working in the wild before the spec PR gets under way...

  - ...and we should formally track the PR for the spec itself.

Generate it as HTML from labels & key/value stuff from GH issues?

Initial grid for gathering together the pre-organisation spec proposals: <https://docs.google.com/spreadsheets/d/1--rr3uzg332bKfW1_IE2vTYT0HPWXgBPAXaNdv8HWKs/edit#gid=0>

