# Proposal: A Login API with different types of identifier

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1-6ZSSW5YvCGhVFDyD2QExAUAdpCWjccvJT5xiyTTG2Y/edit#heading=h.79ot48krpkq7) to Markdown.

## Problem:

In Riot, we want to allow users to log idasdn with either their mxid or one of the 3pids we have recorded for them in their account details.

The login API currently takes either mxid / password or medium / address / password, allowing login by either mxid or 3pid.

However, some of these 3pids, eg. phone numbers are not natural for the user to provide in their canonicalised form, and we don’t wish to put the burden of canonicalisation on the clients. The medium / address / password form of login is therefore inadequate for such 3pids.


## Proposed Solutions:

1. Add another format of identifier that the login API will accept: this would be specific to one type of 3pid, eg country code / phone number / password

2. Make a separate login type (in addition to m.login.password) that also uses password to authenticate, but takes a different identifier.

3. Give the client a separate canonicalisation API and require that it hits this API, then uses the medium / address / password form of login.

## Chosen Solution

We opt for 1, with the refinement that we break the identifier out into its own typed object. This object will initially have 3 forms, but be extensible by adding more types. It introduced the `m.id` namespace of types for identifiers.

Matrix ID:

    {
        “type”: “m.id.user”,
        “user”: “bob”, // or @bob:example.com
    }

3Pid (generic):

    {
        “type”: “m.id.thirdparty”,
        “medium”: “email”,
        “address”: “bob:example.com”,
    }

Phone number:

This (and potentially other forms in the future) map to the above form after canonicalisation.

    {
        “type”: “m.id.phone”,
        “country”: “GB”,
        “number”: “07700900001”,
    }

This means the API will take object of the form:

    {
        “type”: “m.login.password”,
        “identifier”: {
            ...
        },
        “password”: “swordfish”,
    }

Note that ‘type’ is re-used in two levels here: this makes the typing of objects consistent at both levels.


The API will also, for the time being, accept the old forms:

    {
        “type”: “m.login.password”,
        “user”: “bob”,
        “password”: “swordfish”,
    }

Or

    {
        “type”: “m.login.password”,
        “medium”: “msisdn”,
        “address”: “447700900001”,
        “password”: “swordfish”,
    }

