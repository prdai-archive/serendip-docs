# Endpoint: `/public/incentives`

## Description

Provides financial incentive data

#### Methods:

- [GET](#method-get)

- [POST](#method-post)

---

## Method: `GET`

## Description

Fetches financial incentive data for the /incentives page.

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
      "status": "<Status>",
      "lastUpdate": "<Timestamp>",
      "created": "<Timestamp>"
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

- `status` in response could be one of the following: `planned`, `ongoing`, `completed`.

---

## Method: `POST`

## Description

Fetches financial incentive data for a single article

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

| Parameter | Type   | Description                                                                         | Required |
| --------- | ------ | ----------------------------------------------------------------------------------- | -------- |
| link      | string | This paramters represents the URL where the financial incentives article is located | Yes      |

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
    "status": "<Status>",
    "lastUpdate": "<Timestamp>",
    "created": "<Timestamp>"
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

- `status` in response could be one of the following: `planned`, `ongoing`, `completed`.
