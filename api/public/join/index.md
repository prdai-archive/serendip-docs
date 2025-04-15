# Endpoint: `/public/join`

## Description

Submit an application to join the organization.

#### Methods:

- [POST](#method-post)

---

## Method: `POST`

### Request

#### Headers

| Key          | Value            | Required |
| ------------ | ---------------- | -------- |
| Content-Type | application/json | Yes      |

#### Body

```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "+1-555-123-4567",
  "interests": "Community Outreach"
}
```

| Parameter | Type   | Description                         | Required |
| --------- | ------ | ----------------------------------- | -------- |
| name      | string | Full name of the applicant          | Yes      |
| email     | string | Contact email                       | Yes      |
| phone     | string | Phone number                        | No       |
| interests | string | Areas of interest (comma‑separated) | No       |

### Validations

- `name`:
  - If missing return [`400`](#400-bad-request) with message: `Name is required`.
- `email`:
  - If invalid retrun [`400`](#400-bad-request) with message: `Invalid email format`.
  - If the email already exist return [`409`](#409-conflict) with message: `Application already submitted`.

### Responses

#### 200 OK

```json
{
  "success": true
}
```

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
  "message": "<message>"
}
```
