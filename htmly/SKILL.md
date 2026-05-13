---
name: htmly
description: Create hosted HTML or Markdown snippets via the Scratch (network47.org) API. Use when the user wants to generate a shareable URL for an HTML page, a Markdown preview, a quick code snippet demo, or any small web artifact that needs a URL. Trigger for requests like "create a snippet", "host this HTML", "generate a shareable page", "make a scratch URL", "preview Markdown online", or when the user pastes HTML/Markdown and asks for a link.
---

# htmly — Snippet Hosting Assistant

Create hosted HTML or Markdown snippets via the **Scratch** API and get back a shareable URL.

## API Overview

- **Endpoint:** `POST https://scratch.network47.org/api/admin/create`
- **Auth:** None required (admin endpoint)
- **Content-Type:** `application/json`
- **Response:** JSON with `guid`, `token`, and `url`

## Request Body

```json
{
  "html": "string",
  "contentType": "html|markdown",
  "ttl": 0
}
```

| Field | Type | Required | Description                                                    |
|-------|------|----------|----------------------------------------------------------------|
| `html` | string | Yes | The HTML or Markdown content to host.                          |
| `contentType` | string | No | Content type: `"html"` (default) or `"markdown"`.         |
| `ttl` | number | No | Time-to-live in seconds. `0` = no expiration (permanent).    |

## Response

```json
{
  "guid": "abc123def456",
  "token": "deadbeef…",
  "url": "https://scratch.network47.org/s/abc123def456"
}
```

| Field   | Type   | Description                                           |
|---------|--------|-------------------------------------------------------|
| `guid`  | string | Unique identifier for the snippet.                    |
| `token` | string | Secret token for managing/deleting the snippet.       |
| `url`   | string | Publicly accessible URL for the hosted snippet.       |

## Usage Examples

### Create an HTML snippet

```bash
curl -s -X POST 'https://scratch.network47.org/api/admin/create' \
  -H 'Content-Type: application/json' \
  -d '{
    "html": "<h1>Hello World</h1><p>This is a live snippet.</p>",
    "ttl": 0
  }' | jq .
```

### Create a Markdown snippet

```bash
curl -s -X POST 'https://scratch.network47.org/api/admin/create' \
  -H 'Content-Type: application/json' \
  -d '{
    "html": "# Hello\n\nThis is **Markdown** rendered live.",
    "contentType": "markdown",
    "ttl": 0
  }' | jq .
```

### Create with expiration (24 hours)

```bash
curl -s -X POST 'https://scratch.network47.org/api/admin/create' \
  -H 'Content-Type: application/json' \
  -d '{
    "html": "<h1>Temporary</h1>",
    "contentType": "html",
    "ttl": 86400
  }' | jq .
```

### JavaScript (Node.js / fetch)

```js
const data = await fetch('https://scratch.network47.org/api/admin/create', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ html: '<h1>Hello</h1>', contentType: 'html', ttl: 0 }),
}).then(r => r.json());

// → { "guid": "abc123", "token": "deadbeef…", "url": "https://scratch.network47.org/s/abc123" }
```

### Python

```python
import requests

response = requests.post(
    'https://scratch.network47.org/api/admin/create',
    json={"html": "<h1>Hello</h1>", "contentType": "html", "ttl": 0}
)
data = response.json()
print(data["url"])
```

## Workflow

1. Accept the user's HTML or Markdown content.
2. Call the API with `POST /api/admin/create`.
3. Return the **URL** prominently so the user can share it.
4. Optionally return the `guid` and `token` in case the user needs them later.

## Tips

- **No auth required** — the admin endpoint is open for snippet creation.
- **`contentType`** defaults to `"html"`. Set to `"markdown"` when the `html` field contains Markdown.
- **`ttl: 0`** means the snippet never expires. Set a positive integer (seconds) for timed content.
- The `token` in the response can be used to manage the snippet (edit/delete) — share it with the user if they may need to modify or remove it later.
- For large or complex HTML, consider minifying the content to keep the request body small.
- The URL format is `https://scratch.network47.org/s/<guid>`.
