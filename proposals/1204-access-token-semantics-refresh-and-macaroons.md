# Matrix Authorisation

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1mdis1LQcoOSVRElszEmrAWZGIX0jX_croSha-X5oe_w/edit#heading=h.3zmkga77kwe3) to Markdown.

Previously: <https://docs.google.com/document/d/1lEYHRMQ0SZqbs5mNqbBfz8KdSSIIG9hw6ScP5S5jMiY>


## 1. Should we support replacement of access tokens?

Previously, the spec mandated that clients should read the refresh_token from a /login response, then when they got an UNKNOWN_TOKEN error from any API call, they should do a /tokenrefresh call to get a new one. However, we don't know of any clients which implemented it, nor servers which enforced it.

<https://github.com/matrix-org/matrix-doc/pull/387#discussion_r81044336> questions whether they are worthwhile.

A counterproposal was a way of asking clients to start using a new access token rather than getting them to do a dance to request a new one (for instance, sending a new one back in a header). This might be a bit easier for clients to implement, though it has other disadvantages. In principle though, it amounts to the same thing: giving access tokens a limited lifespan and replacing them without a new /login.


### Advantages

1. Limits exposure if an access token leaks. Particularly given that access tokens (currently) end up in query-params, it is easy for them to leak. One advantage of giving an access token a limited lifetime is that it limits the amount of damage an attacker can do if he gets hold of one.\
\
    Counterarguments:

   - The attacker can do plenty of damage in the time he has.

   - There are better ways to solve this problem: for instance, moving the access token out of query-params, and treating the access token as a private key which is used to sign requests.

2. You can only use a refresh token once, so if an attacker gets hold of one, he blows his cover as soon as he uses it.

3) Having a second, more powerful, token, allows better UX for handling leaked access tokens. If you realise you've leaked your access token, you can just do a tokenrefresh to get a new one.\
\
    Counterarguments:

   - The alternative is a logout/login cycle, which isn't too arduous; it's not obvious that the overhead of a forced refresh is worth it.

    Of course, we could have tokenrefresh without server-side access-token expiry, which might be a nice compromise.

4. Having a second, more powerful, token, also allows better UX for "Make sure only my client is logged in".
   
   This came from eternaleye, and TBH I don't really follow it. The idea is that you have an endpoint which invalidates all access tokens, and gives the caller a new one (like an uber tokenrefresh). It's powerful, so shouldn't just use an access token. Apparently using a refresh token makes it ok.

5) If you don't care _too_ much about revoking access tokens quickly, it means that you don't need to do a database hit each time you see an access token. For example, in a hypothetical world where stuff on the media server needs auth, it doesn't have to go and ask synapse if an access token is valid on every hit: it just assumes it is until it expires.\
\
    Counterarguments:

   - this makes the common case hard so that we can make the unusual case (a distributed synapse) easier.

   - It only works if you are prepared for your access tokens to go on being used after revocation up to the end of their lifetime - which you might be, if the lifetime is relatively short and the request relatively safe. But in that case you might as well just cache the auth in your distributed service and ask the auth service if the token is still valid every so often.

6. What if [Mordac](http://dilbert.com/strip/2012-07-01) mandates that the user types in their password every 5 minutes? We could spec /tokenrefresh to use the interactive-auth api so that the client has a way to prompt for the password.\
\
    Counterarguments:
    
    - It's not obvious why this is an easier path for clients to implement than using /login.


### Disadvantages

1. It's non-trivial to implement in a client\
\
    Counterarguments:

   - I'm not sure I buy this. [Here](https://github.com/matrix-org/matrix-js-sdk/commit/1b4b7fdd9f94160ba253ae519657aac9c515116e?w=1) is a working implementation for the js-sdk. It's not exactly rocket science.

   - We shouldn't dismiss things just because they are non-trivial. We should of course consider alternatives, but sometimes things are important but also non-trivial.

2. Client authors will forget/not get around to implementing it, and users will wonder why they are randomly being logged out\
\
    Counterarguments:
    
    - As per above.

3. People are going to wind up wanting long-lived access tokens anyway, for scripts and that\
\
    Counterarguments:
    
    - Perhaps we could apply other restrictions to long-lived access tokens, like IP locking?

   - It doesn't stop us expiring access tokens in the general case

4. It's cognitive load in the spec, which we could do without.

5. At this rate, we're never going to get round to making them work anyway - and they are just a lie in the meantime.


### Conclusions

The status quo is that, whatever the spec may say, we don't really implement tokenrefresh. (Synapse provides the tokenrefresh endpoint but doesn't enforce its use; we don't know of any clients or any other servers which implement it at all).

We'd need good reasons to force them on every client (or even every server), and the arguments in favour don't seem to justify them.

In short: let's retain the status quo, and move towards taking refresh tokens out of the spec rather than supporting them in clients and servers.


## 2. Should we specify that access tokens be macaroons?

(as opposed to defining them as opaque strings which the client shouldn't interpret)


### Advantages

The point of specifying them as macaroons is that clients can add caveats so that they can hand out restricted access tokens to other clients. However, that relies on suitable caveats being specified - and at the moment there aren't any. So the advantage is: in the future, we could specify suitable caveats, and clients could start adding them.

Counterarguments:

- Clients can't just start adding caveats unless the server supports them - so we'd need a sensible fallback mechanism anyway. It's not hard to envisage changes to /login which let a client know it's sensible to add caveats.


### Disadvantages

Macaroons are easy to [fuck up](https://matrix.org/blog/2016/07/08/critical-security-vulnerability-in-synapse-0-12-to-0-16-1-inclusive/). Why are we forcing server implementors to use them?


### Conclusions

Let's specify access tokens and login tokens as opaque strings for now.
