# API Reference

This document provides detailed information about the Comicker Back End API endpoints, including request formats, example payloads, and response structures.

**TODO:** Verify actual endpoint paths, authentication requirements, and response formats against the deployed API. The examples below are based on the template.yaml configuration and may need adjustment.

## Base URL

- **Local Development:** `http://127.0.0.1:3000`
- **Production:** `https://{api-gateway-id}.execute-api.us-east-1.amazonaws.com`

## Endpoints

### 1. List Comics (Paginated)

Retrieves a paginated list of comics, ordered by last updated timestamp (descending).

**Endpoint:** `GET /comics/{pageId}`

**Path Parameters:**
- `pageId` (integer, required) - Zero-based page number (0 for first page)

**Response:**
```json
{
  "comics": [
    {
      "comicId": "abc123",
      "title": "My First Comic",
      "panels": [
        {
          "panelId": "panel1",
          "imageUrl": "https://example.com/panel1.png",
          "votes": 42
        }
      ],
      "createDate": "2025-01-15T10:30:00Z",
      "lastUpdated": "2025-01-20T14:22:00Z"
    }
  ],
  "pageId": 1
}
```

**Notes:**
- Returns up to 10 comics per page (configured as `PAGE_LIMIT` in `common/comic_table.py`)
- `pageId` in response is the next page number, or `null` if no more pages
- Comics are ordered by `lastUpdated` descending (most recent first)

**Example Request:**
```bash
curl http://127.0.0.1:3000/comics/0
```

**TODO:** Verify the exact response structure, especially the panels array format and whether authentication is required.

---

### 2. Get Comic by ID

Retrieves a single comic by its unique identifier.

**Endpoint:** `GET /comics/comic/{comicId}`

**Path Parameters:**
- `comicId` (string, required) - Unique identifier for the comic

**Response:**
```json
{
  "comicId": "abc123",
  "title": "My First Comic",
  "panels": [
    {
      "panelId": "panel1",
      "imageUrl": "https://example.com/panel1.png",
      "votes": 42,
      "text": "Panel 1 caption"
    },
    {
      "panelId": "panel2",
      "imageUrl": "https://example.com/panel2.png",
      "votes": 38,
      "text": "Panel 2 caption"
    }
  ],
  "createDate": "2025-01-15T10:30:00Z",
  "lastUpdated": "2025-01-20T14:22:00Z"
}
```

**Example Request:**
```bash
curl http://127.0.0.1:3000/comics/comic/abc123
```

**Error Response (404):**
```json
{
  "error": "Comic not found",
  "comicId": "abc123"
}
```

**TODO:** Confirm error response format and status codes (404, 500, etc.).

---

### 3. Create Comic

Creates a new comic with the provided title and panel data.

**Endpoint:** `POST /comics/comic/create`

**Request Headers:**
- `Content-Type: application/json`

**Request Body:**
```json
{
  "comicId": "unique-comic-id-123",
  "title": "My New Comic",
  "panels": [
    {
      "panelId": "panel1",
      "imageUrl": "https://example.com/image1.png",
      "votes": 0,
      "text": "First panel caption"
    },
    {
      "panelId": "panel2",
      "imageUrl": "https://example.com/image2.png",
      "votes": 0,
      "text": "Second panel caption"
    }
  ]
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "comicId": "unique-comic-id-123",
  "message": "Comic created successfully"
}
```

**Example Request:**
```bash
curl -X POST http://127.0.0.1:3000/comics/comic/create \
  -H "Content-Type: application/json" \
  -d '{
    "comicId": "test-comic-001",
    "title": "Test Comic",
    "panels": [
      {
        "panelId": "panel1",
        "imageUrl": "https://example.com/test.png",
        "votes": 0
      }
    ]
  }'
```

**Validation Notes:**
- `comicId` must be unique (primary key constraint)
- `title` is required
- `panels` should be a valid JSON array

**Error Response (400):**
```json
{
  "error": "Invalid request",
  "message": "Missing required field: title"
}
```

**TODO:**
- Verify if `comicId` is generated server-side or client-provided
- Confirm panel structure requirements
- Check if authentication/authorization is required
- Document any field length limits or validation rules

---

### 4. Vote on Comic

Updates voting information for comic panels. This endpoint allows users to vote on individual panels within a comic.

**Endpoint:** `PUT /comics/comic/{comicId}/vote`

**Path Parameters:**
- `comicId` (string, required) - Unique identifier for the comic

**Request Headers:**
- `Content-Type: application/json`

**Request Body:**
```json
{
  "panels": [
    {
      "panelId": "panel1",
      "imageUrl": "https://example.com/image1.png",
      "votes": 43,
      "text": "Panel caption"
    },
    {
      "panelId": "panel2",
      "imageUrl": "https://example.com/image2.png",
      "votes": 39,
      "text": "Panel caption"
    }
  ]
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "comicId": "abc123",
  "message": "Comic updated successfully"
}
```

**Example Request:**
```bash
curl -X PUT http://127.0.0.1:3000/comics/comic/abc123/vote \
  -H "Content-Type: application/json" \
  -d '{
    "panels": [
      {
        "panelId": "panel1",
        "votes": 43
      }
    ]
  }'
```

**Notes:**
- The entire panels array is replaced with the provided data
- The `lastUpdated` timestamp is automatically updated
- Vote counts should be incremented appropriately by the client

**Error Response (404):**
```json
{
  "error": "Comic not found",
  "comicId": "abc123"
}
```

**TODO:**
- Verify if this is a full panel replacement or a vote increment operation
- Confirm if there's vote validation (e.g., user can only vote once)
- Check if authentication is required to prevent vote manipulation
- Document any rate limiting or abuse prevention mechanisms

---

## Error Handling

All endpoints may return the following error responses:

### 400 Bad Request
```json
{
  "error": "Bad Request",
  "message": "Invalid request format or missing required fields"
}
```

### 404 Not Found
```json
{
  "error": "Not Found",
  "message": "The requested resource does not exist"
}
```

### 500 Internal Server Error
```json
{
  "error": "Internal Server Error",
  "message": "An unexpected error occurred"
}
```

**TODO:** Verify actual error response formats and status codes used by the Lambda functions.

---

## Authentication

**TODO:** Document authentication requirements. Determine if:
- The API is public or requires authentication
- What authentication method is used (API keys, JWT, AWS IAM, etc.)
- How to obtain and pass authentication credentials
- Which endpoints require authentication

---

## Rate Limiting

**TODO:** Document any rate limiting policies:
- Requests per second/minute/hour limits
- Rate limit headers returned in responses
- Behavior when limits are exceeded

---

## CORS Configuration

**TODO:** Document CORS settings for the API Gateway:
- Allowed origins
- Allowed methods
- Allowed headers
- Whether credentials are supported

---

## Data Models

### Comic Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `comicId` | string | Yes | Unique identifier for the comic |
| `title` | string | Yes | Comic title |
| `panels` | array | Yes | Array of panel objects (stored as JSONB) |
| `createDate` | timestamp | Auto | Timestamp when comic was created |
| `lastUpdated` | timestamp | Auto | Timestamp of last update |

### Panel Object (Structure may vary)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `panelId` | string | Yes | Unique identifier for the panel |
| `imageUrl` | string | Yes | URL to panel image |
| `votes` | integer | Yes | Number of votes for this panel |
| `text` | string | No | Caption or text for the panel |

**TODO:** Verify the exact panel structure by inspecting actual API responses or frontend code.

---

## Testing the API

### Using curl

All examples in this document use curl. To pretty-print JSON responses, pipe through `jq`:

```bash
curl http://127.0.0.1:3000/comics/0 | jq
```

### Using Postman

1. Import the endpoints into Postman
2. Set the base URL to `http://127.0.0.1:3000` for local testing
3. Add appropriate headers (Content-Type, authentication if required)
4. Save requests in a collection for reusability

### Using Python

```python
import requests

# Get comics
response = requests.get('http://127.0.0.1:3000/comics/0')
comics_data = response.json()
print(comics_data)

# Create comic
comic_payload = {
    "comicId": "python-test-001",
    "title": "Python Test Comic",
    "panels": [{"panelId": "p1", "imageUrl": "http://example.com/img.png", "votes": 0}]
}
response = requests.post('http://127.0.0.1:3000/comics/comic/create', json=comic_payload)
print(response.json())
```

---

## Next Steps

1. Test each endpoint with the local SAM server
2. Verify request/response formats match the documentation
3. Update this document with actual response examples
4. Document any authentication mechanisms
5. Add examples of error responses with actual error messages
6. Consider adding API versioning strategy if not present
