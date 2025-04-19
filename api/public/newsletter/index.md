# Endpoint: `/public/newsletter`

## Description

This endpoint is used to subscribe an email address to the newsletter.

#### Methods:

- [POST](#method-post)

---

## Method: `POST`

## Description

This method subscribes the provided email to the newsletter mailing list.

## Request

### Headers

| Key          | Value            | Required |
| ------------ | ---------------- | -------- |
| Content-Type | application/json | Yes      |

### Request Body

```json
{
  "email": "user@example.com"
}
```

| Parameter | Type   | Description                    | Required |
| --------- | ------ | ------------------------------ | -------- |
| email     | string | The email address to subscribe | Yes      |

## Validations

`email`:

- If `email` does not exist, return [`400`](#400-bad-request) with message: `Email is required`
- If `email` is not valid, return [`400`](#400-bad-request) with message: `Invalid email format`

## Response

### Success Response (201 Created)

```json
{
  "success": true
}
```

### Error Responses

#### 400 Bad Request

```json
{
  "detail": "<message>"
}
```

#### 409 Conflict

```json
{
  "detail": "Email already subscribed"
}
```

#### 500 Internal Server Error

```json
{
  "detail": "Failed to subscribe email"
}
```

## Notes:

- Ensure that the email is valid and not already subscribed to avoid conflicts.
- A rate limit of 5 requests per minute per IP address is enforced.
