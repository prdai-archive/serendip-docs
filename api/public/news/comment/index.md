# Endpoint: `/news/comment`

## Description

Update or post a comment on a news article. Used to edit an existing comment or add a reply to another.

#### Methods:

- [POST](#method-post)

---

## Method: `POST`

### Description

Allows a user to post a new comment or reply to an existing comment on a news article. If the `reply` field is provided, the comment will be treated as a reply to another comment.

---

## Request

### Headers

| Key          | Value            | Required |
| ------------ | ---------------- | -------- |
| Content-Type | application/json | Yes      |

---

### Request Body

```json
{
  "name": "John Doe",
  "text": "This is a great article!",
  "time": "2025-04-15T10:00:00Z",
  "reply": "commentId123"
}
```

| Parameter | Type   | Description                                     | Required |
| --------- | ------ | ----------------------------------------------- | -------- |
| name      | string | Name of the person posting the comment          | Yes      |
| text      | string | Content of the comment                          | Yes      |
| time      | string | ISO 8601 timestamp of when the comment was made | Yes      |
| reply     | string | ID of the comment being replied to (if any)     | No       |

---

## Validations

- `name`: Must be a non-empty string.
- `text`: Must be a non-empty string.
- `time`: Must be a valid ISO 8601 timestamp.
- `reply`: If provided, must be a valid existing comment ID.

Failure to meet these conditions will return:

#### 400 Bad Request

```json
{
  "success": false,
  "message": "Invalid input: <specific reason>"
}
```

---

## Response

### Success Response (200 OK)

```json
{
  "success": true,
  "message": "Comment submitted successfully"
}
```

---

### Error Responses

#### 400 Bad Request

```json
{
  "success": false,
  "message": "<message>"
}
```

#### 409 Conflict

```json
{
  "success": false,
  "message": "Duplicate comment or invalid reply reference"
}
```

---

## Notes

- This endpoint assumes the client is authorized to comment. Ensure authentication tokens are provided if required.
- `reply` must point to a valid existing comment ID in the same article thread.
- Timestamps should be in UTC format using ISO 8601 (e.g., `2025-04-15T10:00:00Z`).
