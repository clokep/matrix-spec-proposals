# User Directory

> [!NOTE]  
> This was converted from the [Google Docs](https://docs.google.com/document/d/1Xc9lAM-FiIC66Z5pnaI4D5zqAqcFcZ5uHr3bYT-DWVk/edit) to Markdown.

```
POST /user_directory/search
{
    "search_term": "foo",
    "limit": 10
}

HTTP/1.1 200 OK
{
    "results": [
        {
            "user_id": "@foo:bar.com",
            "display_name": "Foo",
            "avatar_url": "mxc://bar.com/foo"
        }
    ],
    "limited": false
}
```

The “limited” flag indicates if the result list has been truncated by the limit.
