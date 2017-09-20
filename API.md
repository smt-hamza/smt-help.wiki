*[Swagger Docs](http://api.smallteaser.io/api-docs/index.html#/articles)*

**When saving the initial draft of the article, the following endpoint should be used:**

**POST	/v1/articles**

This endpoints expects the following JSON body:

```json
{
  "title": "string",
  "sections": [
    {
      "type": "string",
      "data": "string",
      "options": {}
    }
  ],
  "author": {
    "id": "string",
    "fullName": "string",
    "profileUrl": "string",
    "thumbnailUrl": "string"
  },
  "teaserText": "string",
  "tags": [
    "string"
  ],
  "lanuageCode": "string",  
  "series": "string",
  "shareImageVersionId": "string",
  "facebookImageVersionId": "string",
  "allowedInPublications": false,
  "allowComments": false,
  "limitToPublications": [
    "string"
  ],
  "draft": false,
  "autoAllowPublicationEdits": false
}
```

None of the porperties are mandatory when executing this request.

The POST endpoint will create a new article ID which can be used for subsequent PUT requests.

**When the content of the article is modified, the following endpoint should be used:**

**PUT	/v1/articles/:articleId/content/latest**

This endpoints expects the following JSON body:

```json
{
  "title": "string",
  "sections": [
    {
      "type": "string",
      "data": "string",
      "options": {}
    }
  ],
  "draft": false
}
```

Invoking this endpoint will save the content to the existing version (if the existing is still in draft), or create a new version (if the existing is not in draft anymore)

When the draft is set to false, it means the article is ready for publishing

**When the metadata dialog box loads, it can use the following endpoint to retrieve the current metadata**

**GET	/v1/articles/:articleId/metadata**

This endpoint will return the following JSON:

```json
{
  "teaserText": "string",
  "author": {
    "id": "string",
    "fullName": "string",
    "profileUrl": "string",
    "thumbnailUrl": "string"
  },
  "tags": [
    "string"
  ],
  "lanuageCode": "string",
  "series": "string",
  "shareImageVersionId": "string",
  "facebookImageVersionId": "string",
  "allowedInPublications": false,
  "allowComments": false,
  "limitToPublications": [
    "string"
  ],
  "autoAllowPublicationEdits": false
}
```

**When the metadata of the article is modified, the following endpoint should be used:**

**PUT	/v1/articles/:articleId/metadata**

This endpoints expects the following JSON body:

```json
{
  "teaserText": "string",
  "author": {
    "id": "string",
    "fullName": "string",
    "profileUrl": "string",
    "thumbnailUrl": "string"
  },
  "tags": [
    "string"
  ],
  "lanuageCode": "string",
  "series": "string",
  "shareImageVersionId": "string",
  "facebookImageVersionId": "string",
  "allowedInPublications": false,
  "allowComments": false,
  "limitToPublications": [
    "string"
  ],
  "autoAllowPublicationEdits": false
}
```

Invoking this endpoint will save the metadata, overriding the existing values.

**In case the editor is used for an existing article, the following endpoints can be used to retrieve the latest content:**

**GET	/v1/articles/:articleId/content/latest**

This endpoint will return the following JSON:

```json
{
  "title": "string",
  "sections": [
    {
      "type": "string",
      "data": "string",
      "options": {}
    }
  ],
  "status": "string",
  "lastStatusChangedOn": "string",
  "version": 0,
  "editedBy": {
    "id": "string",
    "fullName": "string",
    "profileUrl": "string",
    "thumbnailUrl": "string"
  },
  "reviewedBy": {
    "id": "string",
    "fullName": "string",
    "profileUrl": "string",
    "thumbnailUrl": "string"
  },
  "createdOn": "string"
}
```

This response can be used to pre-populate the editor. Afterwards, the **POST /v1/articles/:articleId/content** endpoint needs to be used to persist changes. 