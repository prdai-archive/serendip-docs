# Endpoint: `GET /public/join/volunteer`

## Description

Provides volunteer information.

#### Methods:

- [GET](#method-get)
- [POST](#method-post)

---

## Method: `GET`

## Description

Fetch testimonials from past volunteers.

## Request

### Headers

| Key          | Value            | Required |
| ------------ | ---------------- | -------- |
| Content-Type | application/json | Yes      |

## Response

### Success Response (200 OK)

```json
{
  "success": true,
  {
    "id": "<Generated ID>",
    "name": "<Name of Volunteer>",
    "testimonial": "<Testemonial Data>"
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

---

## Method: `POST`

## Description

Submit your application to volunteer.

## Request

### Headers

| Key          | Value            | Required |
| ------------ | ---------------- | -------- |
| Content-Type | application/json | Yes      |

### Request Body

```json
{
  "name": "Sam Patel",
  "email": "sam@example.com",
  "skills": "Event Planning, Fundraising",
  "availability": "Weekends"
}
```

| Parameter    | Type   | Description                               | Required |
| ------------ | ------ | ----------------------------------------- | -------- |
| name         | string | Full name                                 | Yes      |
| email        | string | Contact email                             | Yes      |
| skills       | string | Comma‑separated list of skills            | No       |
| availability | string | When you can volunteer (e.g., “Weekends”) | No       |

## Validations

- `name`:
  - If missing return [`400`](#400-bad-request-1) with message: `Name is required`.
- `email`:
  - If invalid retrun [`400`](#400-bad-request-1) with message: `Invalid email format`.
  - If the email already exist return [`409`](#409-conflict) with message: `Application already submitted`.

## Responses

### Success Response (200 OK)

```json
{
  "success": true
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

#### 409 Conflict

```json
{
  "success": false,
  "message": "<message>"
}
```
