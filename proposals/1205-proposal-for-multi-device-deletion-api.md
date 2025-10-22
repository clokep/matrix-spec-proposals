# Proposal for multi-device deletion API

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1LaA9Q96ytumLmE-eAscONMMX5rE26ri4G7uj-rmltbs/edit) to Markdown.

## Background

(See [previous doc](https://docs.google.com/document/d/1H8Z5b9kGKuvFkfDR1uQHaKdYxBD03ZDjMGH1IXQ0Wbw) for device management API.)

Deleting devices has security implications: It invalidates the access\_token assigned to the device, so if an attacker gets hold of an access\_token, he can log out the real user (and do it repeatedly every time he tries to log in to invalidate the attacking access\_token).

We therefore want to do user-interactive auth on device deletion. But users tend to end up with tens of devices which need deleting, and having to do UI auth for each one would suck balls. Hence we'd like an endpoint to delete multiple devices at once.


## Proposal

`POST /delete_devices`

Takes a body like:

    {
        "devices": [ "<device_id>", "<device_id>" ]
    }

Returns an empty body `{}`. (We don't distinguish between "device didn't exist" and "device used to exist and doesn't any more.")

"We deleted half the devices and then got a database error" is a 500 error. We don't attempt to tell the user about any successfully-deleted devices in this case.


