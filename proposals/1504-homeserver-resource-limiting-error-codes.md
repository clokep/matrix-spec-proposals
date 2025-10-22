# Homeserver resource limiting error codes proposal

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1_CgwkfLznU56fwLUFZXFnKivzVUPjjNsTO0DpCB9ncM/edit?usp=sharing) to Markdown.

## Problem

Homeserver hosts want to place limits on the amount of resources that the HS is able to use. Users need to know when the HS has reached these limits. In some cases this will be signalled via error codes returned when an operation fails because of a resource limit. 

Specifically, the following APIs will return a 403 response to express that a resource limit has been reached

- [/\_matrix/client/r0/register](https://matrix.org/docs/api/client-server/#!/User32data/register)

- [/\_matrix/client/r0/login](https://matrix.org/docs/spec/client_server/r0.3.0.html#id143)

- [/\_matrix/static/client/login/](https://matrix.org/docs/spec/client_server/r0.3.0.html#login-fallback)

- [/\_matrix/client/r0/sync](https://matrix.org/docs/spec/client_server/r0.3.0.html#id168)

- [/\_matrix/client/r0/rooms/{roomId}/state/](https://matrix.org/docs/spec/client_server/r0.3.0.html#id182)

- [/\_matrix/client/r0/rooms/{roomId}/send/{eventType}](https://matrix.org/docs/spec/client_server/r0.3.0.html#id183)

## Proposed error codes

M\_SOFT\_LIMIT\_EXCEEDED - A subset of users have been disallowed from using the service. For example perhaps the permissible monthly active user limit has been reached, the existing monthly active cohort may continue to use the service, but subsequent new or return users cannot.

M\_HARD\_LIMIT\_EXCEEDED - All users have been disallowed from using the service. For example, the allocation for disk space usage has been exceeded. 

In both cases the error will come with a human readable description to describe the specific limit that has been reached. In future we can provide some sub-error codes to support i18m.
