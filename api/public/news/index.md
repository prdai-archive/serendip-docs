# Endpoint: `/public/news`

## Description

Provides news data

#### Methods:

- [GET](#method-get)

- [POST](#method-post)

---

## Method: `GET`

## Description

Fetches news data for the /news page.

## Request

### Headers

| Key          | Value            | Required |
| ------------ | ---------------- | -------- |
| Content-Type | application/json | Yes      |

### Query Parameters

| Param   | Value   | Required | Default |
| ------- | ------- | -------- | ------- |
| summary | boolean | Yes      | true    |

## Valdiations

- If `summary` param is true or missing, return [`200`](#success-response-200-ok) with summary.

- If `summary` param is false, return [`200`](#success-response-200-ok) without summary.

## Response

### Success Response (200 OK)

```json
{
  "success": true,
  "data": {
    {
      "id": "<Generated ID>",
      "title": "<Title>",
      "image": "<Image Link>",
      "summary": "<Summary>",
      "lastUpdate": "<Timestamp>",
      "created": "<Timestamp>",
      "tags": "<Array of Tags>"
    }
  }
}
```

### Error Responses

#### 400 Bad Request

```json
{
  "success": false,
  "message": "Invalid request"
}
```

## Notes:

- Generated ID must be the primary key from the database.

- Summary must include the first 100 words from the related resource and then three dots (`...`) needs to be appended at the end.

- The URL for the page will be generated on runtime, and will follow the following critera: /year/month/date/first-100-chars-of-title. It is important to note that everything will be in lowercase.

---

## Method: `POST`

## Description

Fetches news data for a single article

## Request

### Headers

| Key          | Value            | Required |
| ------------ | ---------------- | -------- |
| Content-Type | application/json | Yes      |

### Request Body

```json
{
  "link": "/year/month/date/first-100-chars-of-title"
}
```

| Parameter | Type   | Description                                                         | Required |
| --------- | ------ | ------------------------------------------------------------------- | -------- |
| link      | string | This paramters represents the URL where the news article is located | Yes      |

## Validations

`link`:

- If `link` does not exist, return [`400`](#400-bad-request) with message: `Invalid URL`.

- If `link` is malformed i.e. does not follow proper naming critera, return [`400`](#400-bad-request) with message: `Invalid URL`.

## Response

### Success Response (200 OK)

```json
{
  "success": true,
  "data": {
    "id": "<Generated ID>",
    "title": "<Title>",
    "image": "<Image Link>",
    "body": "<Markdown>",
    "lastUpdate": "<Timestamp>",
    "created": "<Timestamp>",
    "tags": "<Array of Tags>"
    "comments": {
      {
        "id": "<Generated ID>",
        "name": "<Name of person posting>",
        "text": "<Comment Text>",
        "time": "<Timestamp>",
        "reply": "<Id which the reply is directed at>"
      }
    }
  }
}
```

### Error Responses

#### 400 Bad Request

```json
{
  "success": false,
  "message": "<message>"
}
```

## Notes:

- Generated ID must be the primary key from the database.

- `body` property in the return object must by validated markdown.
