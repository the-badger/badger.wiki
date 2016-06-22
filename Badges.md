# Authentication

As an authenticated user, visible badges are **limited to the tags you belong to**.  
You can't update, delete nor give a badge unless you are authenticated as an admin.

# Create a badge

You need to be an administrator to do this.

```
POST /badges
```

### Parameters

Name | Type | Description
-----|------|--------------
`title`|`string` | **Required**. Title of the badge.
`description`|`string` | **Required**. A description of the badge, on how to obtain it.
`tags`|`array` of `strings` | Array of tag codes the badge will belong to.

### Example

```json
{
  "title": "Say 'What' Again",
  "description": "To unlock this badge, say 'what' again, I dare you.",
  "tags": [
    "community",
    "movie"
  ]
}
```

### Response

##### Headers
```
Status: 201 Created
Location: https://api.badger.local/badges/1265f62f-f4ff-11e5-832b-b86b23bc0685
```

##### Body
```json
{
  "id": "1265f62f-f4ff-11e5-832b-b86b23bc0685",
  "url": "https://api.badger.local/badges/1265f62f-f4ff-11e5-832b-b86b23bc0685",
  "image_url": "https://api.badger.local/uploads/badges/1265f62f-f4ff-11e5-832b-b86b23bc0685.png",
  "title": "Say What Again",
  "description": "To unlock this badge, say what again, I dare you.",
  "tags": [
    {
      "url": "https://api.badger.local/tags/community",
      "name": "Community",
      "code": "community",
      "created_at": "2011-04-10T20:09:31Z",
      "is_default": true
    },
    {
      "url": "https://api.badger.local/tags/movie",
      "name": "Movie",
      "code": "movie",
      "created_at": "2012-07-11T20:00:34Z",
      "is_default": false
    }
  ],
  "possessors": []
}
```