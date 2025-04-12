# Endpoint: `/public`

## Description

Provides public data for the homepage including carousel images, economic news, financial initiatives, and a blog post summary.

#### Methods:

- [GET](#method-get)

---

## Method: `GET`

## Description

Fetches the homepage public content data (carousel images, economic news, financial initiatives, blog post).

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
  "data": {
    "carouselImages": [
      {
        "id": "<Generated ID>",
        "link": "<Link to image>",
        "headline": "<Headline>",
        "headlinePosition": "<TailwindCSS data>",
        "buttonText": "<Button Text>",
        "buttonPosition": "<TailwindCSS data>",
        "buttonLink": "<Button HREF>"
      }
    ],
    "economicNews": [
      {
        "id": "<Generated ID>",
        "title": "<Title>",
        "image": "<Image Link>",
        "summary": "<Summary>",
        "link": "<Link to page>"
      }
    ],
    "financialInitiatives": [
      {
        "id": "<Generated ID>",
        "title": "<Title>",
        "image": "<Image Link>",
        "summary": "<Summary>",
        "link": "<Link to page>"
      }
    ],
    "blogPost": {
      "headline": "<Headline>",
      "image": "<Image Link>",
      "summary": "<Summary>",
      "link": "<Link to page>"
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

- This endpoint is designed to serve public-facing homepage data for fast and easy frontend integration.

- Both Economic News and Financial Initiatives arrays return 4 of the latest objects.

- Carousel Images are seperately set by user [here](#method-post).

- Blog Post returns the latest blog post.

- Generated ID must be the primary key from the database.

- Summary must include the first 100 words from the related resource and then three dots (`...`) needs to be appended at the end.
