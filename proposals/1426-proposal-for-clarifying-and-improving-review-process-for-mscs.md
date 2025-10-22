## Proposal for clarifying and improving review process for MSCs

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1miOde4v98lwxZNQqT40ksBcXGdliign8rfmobDfC5u0/edit) to Markdown.

MSC[ #1426](https://github.com/matrix-org/matrix-doc/issues/1426)


### Problems:

- We haven’t been explicit enough about the acceptance criteria for the ‘proposal’ and ‘spec PR’ stage of the Matrix Spec Change process.

- We haven’t specified timings to ensure adequate time is available to gather feedback widely on proposals.

- We haven’t been explicit enough about what changes (if any) can skip the proposal review stage.

- The discussion process in #matrix-spec isn’t working very well, as the volume can be hard to catch up on; different proposal discussions end up overlapping; it’s hard to track conclusions; the conversation does not always have good signal/noise and can deteriorate into flooding or 1:1 side-discussions, and per-MSC discussions can easily get lost and aren’t easy to quickly flip between.


### Proposal:

(based on a RL discussion between Matthew, Anoa, Dave & Ben on 2018-06-25)

- We shift the ‘proposal’ stage of MSCs to a threaded forum system like Discourse (taking inspiration from how <https://internals.rust-lang.org> does it).  Ideally we would use Matrix for this, but given we don’t have forum-style threading there yet, we have to bootstrap somehow and pragmatism ftw. We can always bridge it into Matrix once we /do/ have forum-style threading.

  - This should make it much easier to separate and track the parallel MSC discussions, and support a more async and measured and moderated mode of discussion than today’s chatroom firehose in #matrix-spec.

  - Proposals should still open an issue in order to get an MSC number for tracking the proposal and collating the necessary work. (We vacillated over this in the meeting a bit and concluded that it might be okay to only get an MSC ID when you open a spec PR, but by this point it’s too late - we want the IDs for identification convenience when discussing at the proposal stage really).

  - This replaces the #matrix-spec room in general, which would mainly be for bot announcements as MSCs change state, and more informal discussion as needed.

  - **All** significant discussions in random matrix rooms (be it #matrix-spec or per-MSC rooms) must end up written up on Discourse as the formal record, rather than relying on having to refer to conclusions scattered across Matrix.

  - This can also replace the tendency towards long threaded discussions in Google Docs (and perhaps enable proposal editing tools which don’t support threaded discussions themselves) - any non-trivial comments on the proposal document can simply be linked to a subthread in Discourse for further discussion.

  - However, we’d like to keep using Google Docs (or equivalent) as the primary mechanism for drafting and iterating on the proposal text, because:

    - If we stored the proposal text in the original post for a given MSC thread in Discourse, we would lack the ability to add or track comments to its content, and threading information is not version-aware - i.e. threads will appear to respond to stale versions of the proposal, which would be very confusing.

    - If we stored the proposal text in github, we lack the ability to track comments to their content, as any minor nearby changes in text to the proposal cause the old comments to disappear (which is fine for core and actual spec PRs, but not for proposal text).

    - Consistency with everything we have so far.

  - If a proposal is short and simple enough to fit easily into the initial comment on the Discourse thread for that MSC, then one can skip using Google Docs and just leave it there - a bit like Rust pre-RFCs do.  The expectation is that the majority will either need to start off directly in Google Docs or would be rapidly moved there in order to flesh out the proposal text easily.

    - Perhaps a good rule of thumb is that if the proposal is less than half a page of text in Google Docs, you might as well just outline it on Discourse instead rather than have to keep jumping between tabs.

In terms of clarifications on the actual lifespan of an MSC:

- MSCs should be written for any semantic change of the API which could cause implementers to have to change their behaviour.  (Cosmetic changes; CSS; typos etc can skip directly to spec PR).

* The majority of consensus gathering within the core team and with input from the wider community is intended to occur at the proposal stage.

  - Once the author or shepherd of the proposal believes the proposal is ready to gather consensus, they tag the proposal as ‘ready for review’.

  - The proposal is tagged under problem domain(s) (which defines which subset of core team members’ review is needed to approve it): one of CS/AS, SS, IS/PS or Cryptography. Governance ones (e.g. this proposal) would be tagged for the whole team’s approval.

  - A 5 day timeout starts at this point to gather feedback on the proposal.  We choose 5 days as it spans at least 3 working days, and to set a faster tempo than the 10 days that Rust uses.

    - It means we can’t use TWIM to advertise proposals pending feedback, but instead we’ll advertise it in #matrix-spec (perhaps nagging every day to remind folks how long they have left to provide feedback).

  - Once the 5 days is up, assuming there are no pending significant issues, the core team reviewers for the given problem domain give their approval and the proposal enters ‘spec-pr-missing’.

  - Once someone provides a spec PR for the proposal (probably the author or shepherd but could be anyone wanting to help out), this is reviewed asap by the same set of core team reviewers and once approved immediately merged.

* Prior to a r0 release across all APIs (i.e. while Matrix is still pre-release, prior to \~Aug 2018), the core team reserves the right to skip the MSC process and move straight to spec PRs for spec changes which:

  - Do not impact the behaviour of the ecosystem as it stands today.

  - Fix a spec omission: behaviour which the reference implementations (i.e. synapse/sydent/sygnal) have today which has not been merged into the spec, and which is not considered by the core team to be a bug in synapse.

* The rationale is to ensure we can move as quickly as possible in getting to an initial r0 release that matches the current protocol’s behaviour, without each and every minor spec edit being slowed down by massive debate as if it were an entirely new feature.


## Proposal to use github (from TravisR)

Note: this is a different section to the above text because the proposed changes are fairly drastic. This was discussed in detail with the spec team between 2018-06-25 and 2018-06-28.

- A new github repository would be introduced to track and review proposals

- Proposals are opened as PRs to this repo for review by community

- No significant changes to the timeline (ie: 5 days for review or whatever we decide)

- After being approved, the PR gets merged and a spec PR is started (then that process begins)

- We’d like to use github because:

  - It is one less tab to have open when reviewing things

  - The review tools of github are sufficient for what we need to accomplish: there are comments for longer discussions, collapsible threads, and specific parts of content can be reviewed.

  - There are existing tools to automate the review timeline (thanks Rust!)

- Using github does mean that we’d either have to convert or grandfather in existing documentation

Overall the system is heavily inspired from <https://github.com/rust-lang/rfcs> where they appear to have it working really well. For matrix, it would be nice to give it a try and see how it goes.


### Github v. Discourse

So, the main remaining point of contention here seems to have become a matter of selecting either GH PR comments or Discourse for discussing proposals, especially since Discourse has made a resurgence over at [MSC1421](https://github.com/matrix-org/matrix-doc/issues/1421).  In an effort to break the deadlock, here’s an attempt to look at the tradeoffs:

|                                         |                                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Comparison**                          | **Discourse**                                                                                                                                                                                                                                                                                                                             | **Github PRs**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Mechanism overview:                     | Proposal lives on Google docs (or etherpad or the first discourse comment)Any significant comments (especially threads) happen in discourse. Minor edits (typos etc) could be annotated in gdocs etc. Once there is consensus, there’s a 5 day final comment period, and then a PR is written, reviewed & merged against the spec itself. | Proposal lives in a dedicated GH repository as an MD file, which is PR’d into the repo. All comments happen as GH comments - smaller ones being threaded on the body of the proposal, or more substantial ones being in the linear comments on that PR.Once there is consensus, there’s a 5 day final comment period, and then a PR is written, reviewed & merged against the spec itself.                                                                                                                                                       |
| Threaded discussions                    | All discussions can be threaded, letting insightful content be upvoted and exposed and less insightful stuff be downvoted and hidden; making it easier to organise, digest & archive the discussion                                                                                                                                       | Only annotations can be threaded, meaning that larger scale discussion is linear and can meander, and it’s hard to follow the flattened threaded structure.  There are no tools to moderate and guide the resulting sprawl.                                                                                                                                                                                                                                                                                                                      |
| Threaded annotations                    | Annotations in Google Docs are threaded (although we’d need discipline to move them over to Discourse if they were substantial)                                                                                                                                                                                                           | Annotations in Github are likewise threaded, but at least end up in the same place as the rest of the discussion                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Moderation tools                        | Discourse lets you split threads up and move them into their own topics as a way to manage off-topic discussion and generally curate what’s going on.                                                                                                                                                                                     | Github lets you delete and block people and edit posts, but that’s about it.                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Suitability for annotating text content | Annotations in Google Docs stick around as the document evolves until they are explicitly resolved.                                                                                                                                                                                                                                       | Annotations in Github get hidden whenever any kind of editing occurs to the document (including unrelated formatting changes, if they cause text reflow near the annotation)                                                                                                                                                                                                                                                                                                                                                                     |
| Ease of editing rich text content       | Google Docs is trivial for pulling up and rapidly collaboratively editing richly formatted docs, without having to explicitly commit changes or resolve merge conflicts etc.  It also trivially supports images etc.                                                                                                                      | Github obliges you to edit using an MD editor and explicitly commit & merge-resolve your changes.  It’s (probably) not wysiwyg, and uploading images etc is relatively faffy.                                                                                                                                                                                                                                                                                                                                                                    |
| Historical experience                   | Nobody on the core team seems to have much hands-on experience of Discourse.                                                                                                                                                                                                                                                              | Originally this is precisely how we started working on the spec.  It was \*very\* painful, as the mix of PR annotations and comments could not be linked together; historical annotations were hidden; and massively sprawling comment threads couldn’t be kept on track; branches of conversation interleaved; conclusions were lost; and it was a massive mess.  This is why we moved to Google Docs in the first place. For instance: <https://github.com/matrix-org/matrix-doc/pull/4> <https://github.com/matrix-org/matrix-doc/pull/6> etc |
| Future-proofness                        | We’re likely to have a Discourse<->Matrix bridge in future, which could unify threaded discussions in Discourse with those in Matrix spec rooms. There have been multiple discussions from both communities about building one.                                                                                                           | It feels fairly unlikely that anyone will be building a GH PR<->Matrix bridge any time soon, as few people are likely to be using GH like this, and bridging to a proprietary API is potentially fragile                                                                                                                                                                                                                                                                                                                                         |
| Barrier to trialling                    | We’d have to set one up and get folks to sign up on it; jumping back and forth could be a pain.                                                                                                                                                                                                                                           | No barrier.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Number of sources of truth              | 2: the actual proposal document, and then the threaded discussion around it at Discourse (unless you inlined the document in the first comment of Discourse, but then you lose annotations or versioned comments)                                                                                                                         | 1: the github PR in question.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
