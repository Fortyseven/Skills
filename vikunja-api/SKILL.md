---
name: vikunja-api
description: Vikunja API reference and interaction assistant. Use when the user mentions Vikunja (the open-source task management app), wants to interact with a Vikunja instance via its REST API, needs to look up API endpoints, generate curl commands, write scripts against the Vikunja API, or understand Vikunja API data models. This also applies when the user mentions task management APIs, self-hosted project management APIs, or Vikunja-specific concepts like buckets, Kanban views, task relations, and link shares. Trigger for any Vikunja API question — especially when the user provides a base URL, asks about authentication, endpoint paths, request/response schemas, pagination, filtering, or bulk operations.
---

# Vikunja API Assistant

This skill covers the **Vikunja REST API** (v0.24.x). Vikunja is an open-source self-hosted task management application with a full REST API.

## API Overview

- **Base URL:** `https://<your-instance>/api/v1`
- **Auth:** JWT Bearer tokens via `Authorization: Bearer <token>` header. Always use the `VIKUNJA_TOKEN` environment variable for the token — never prompt the user for credentials. HTTP Basic Auth (username/password) is only used for the initial login endpoint to *obtain* a token.
- **Response format:** JSON (application/json)
- **Pagination:** `page` (integer) and `per_page` (integer) query parameters
- **Error format:** `{"message": "error description"}` or similar error object
- **Rate limiting:** Check `X-RateLimit-*` headers when present

## Authentication Flow

### Basic Auth (Login — to obtain a token)
Use this endpoint to exchange credentials for a JWT token, which should then be set in `VIKUNJA_TOKEN`.

```
POST /api/v1/login
Content-Type: application/json

{
  "username": "your-username",
  "password": "your-password",
  "long_token": false,
  "totp_passcode": "optional-totp-code"
}
```
Response: `{"token": "eyJ..."}`

```bash
# Typical login → token setup
echo "Logging in..."
RESPONSE=$(curl -s -X POST "$BASE/login" \
  -H "Content-Type: application/json" \
  -d '{"username":"'$USERNAME'","password":"'$PASSWORD'"}')
export VIKUNJA_TOKEN=$(echo "$RESPONSE" | jq -r '.token')
```

### API Token Auth (Preferred)
All requests authenticate via `Authorization: Bearer <token>`. **Always read the token from the `VIKUNJA_TOKEN` environment variable** — do not ask the user for credentials.

```bash
# Example: read token from env var
export VIKUNJA_TOKEN="your-jwt-token"
curl -s -H "Authorization: Bearer $VIKUNJA_TOKEN" "$BASE/projects"
```

### OpenID Connect (to obtain a token)
```
POST /api/v1/auth/openid/{provider}
Content-Type: application/json

{
  "code": "openid-auth-code",
  "redirect_url": "https://your-instance/callback",
  "scope": "openid"
}
```
Set the returned token in `VIKUNJA_TOKEN`.

### Register New User
```
POST /api/v1/register
Content-Type: application/json

{
  "username": "newuser",
  "password": "password8+",
  "email": "user@example.com"
}
```
Only needed for initial account creation on a new instance.

## Service Info

Check API status and configuration:
```
GET /api/v1/info
```
Returns auth config, version, and feature flags.

## Core Resources

### Projects (Folders/Workspaces)

**List all projects:**
```
GET /api/v1/projects?s=search-term&page=1&per_page=50&is_archived=false
```

**Create project:**
```
PUT /api/v1/projects
Content-Type: application/json

{
  "title": "Project Name",
  "description": "Optional description",
  "hex_color": "#ff0000",
  "identifier": "PROJ",
  "is_archived": false,
  "is_favorite": false,
  "parent_project_id": null
}
```

**Get single project:**
```
GET /api/v1/projects/{id}
```

**Update project:**
```
POST /api/v1/projects/{id}
Content-Type: application/json

{ "title": "Updated Name" }
```

**Delete project:**
```
DELETE /api/v1/projects/{id}
```

**Duplicate project:**
```
PUT /api/v1/projects/{projectID}/duplicate
Content-Type: application/json

{ "duplicated_project": { "parent_project_id": null } }
```

### Tasks (The Core Resource)

**Create task in project:**
```
PUT /api/v1/projects/{id}/tasks
Content-Type: application/json

{
  "title": "Task title",
  "description": "Detailed description with markdown support",
  "priority": 0,
  "done": false,
  "percent_done": 0,
  "due_date": "2026-06-01",
  "start_date": "2026-05-01",
  "end_date": "2026-06-30",
  "hex_color": "#3366ff",
  "bucket_id": null,
  "repeat_after": 0,
  "repeat_mode": 0
}
```

**Get all tasks (across all projects):**
```
GET /api/v1/tasks/all?s=search-term&page=1&per_page=50
  &sort_by=id&order_by=asc
  &filter=status:open
  &filter_timezone=UTC
  &filter_include_nulls=false
  &expand=subtasks
```

**Get tasks in a specific view:**
```
GET /api/v1/projects/{id}/views/{viewID}/tasks?s=search-term&page=1&per_page=50
  &sort_by=due_date&order_by=asc
  &filter=priority:high
```

**Get single task:**
```
GET /api/v1/tasks/{id}
```

**Update task:**
```
POST /api/v1/tasks/{id}
Content-Type: application/json

{ "title": "Updated title", "done": true }
```

**Bulk update tasks:**
```
POST /api/v1/tasks/bulk
Content-Type: application/json

{
  "task_ids": [1, 2, 3],
  "title": "Updated title for all",
  "done": false
}
```

**Delete task:**
```
DELETE /api/v1/tasks/{id}
```

### Project Views (List, Kanban, Gantt, Table)

**List views for a project:**
```
GET /api/v1/projects/{projectID}/views
```

**Create view:**
```
PUT /api/v1/projects/{projectID}/views
Content-Type: application/json

{
  "title": "My Kanban Board",
  "view_kind": "kanban",
  "bucket_configuration_mode": "manual",
  "filter": ""
}
```
- `view_kind`: `"list"`, `"gantt"`, `"table"`, `"kanban"`
- `bucket_configuration_mode`: `"none"`, `"manual"`, `"filter"`

**Update/Delete view:**
```
POST /api/v1/projects/{projectID}/views/{viewID}  (update)
DELETE /api/v1/projects/{projectID}/views/{viewID}  (delete)
```

**⚠️ CRITICAL: Updating Kanban views** — Vikunja's view update endpoint requires the **complete view object**. If you only send one field (e.g. `done_bucket_id`), it overwrites `bucket_configuration_mode` to `"none"` and wipes the bucket configuration, making the Kanban board appear empty.

To safely update a single field on a Kanban view, **first GET the view to read its current values, then POST all fields**:

```bash
# Step 1: Read the current view
VIEW=$(curl -s -H "Authorization: Bearer $TOKEN" "$BASE/projects/7/views/28")

# Step 2: Update done_bucket_id while preserving all other fields
# Example: set done_bucket_id to bucket 42
curl -s -X POST "$BASE/projects/7/views/28" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Kanban",
    "view_kind": "kanban",
    "filter": "",
    "position": 0,
    "bucket_configuration_mode": "manual",
    "bucket_configuration": [],
    "default_bucket_id": 19,
    "done_bucket_id": 42
  }'
```

View fields you may need to preserve on update:
- `title` — view name (string)
- `view_kind` — `"list"`, `"gantt"`, `"table"`, or `"kanban"` (string, NOT integer)
- `filter` — filter expression (string, empty string = no filter)
- `position` — display order (integer)
- `bucket_configuration_mode` — `"none"`, `"manual"`, or `"filter"` (string)
- `bucket_configuration` — array of bucket IDs for filter mode (array)
- `default_bucket_id` — bucket for tasks with no explicit bucket (integer)
- `done_bucket_id` — bucket for done tasks, or `0`/`null` to disable (integer)

### Kanban Buckets

**List buckets in a view:**
```
GET /api/v1/projects/{id}/views/{viewID}/buckets
```

**Create bucket:**
```
PUT /api/v1/projects/{id}/views/{viewID}/buckets
Content-Type: application/json

{ "title": "To Do", "position": 0, "limit": 0 }
```

**Update/Delete bucket:**
```
POST /api/v1/projects/{id}/views/{viewID}/buckets/{bucketID}  (update)
DELETE /api/v1/projects/{id}/views/{viewID}/buckets/{bucketID}  (delete)
```

**Move task to bucket:**
```
POST /api/v1/projects/{projectID}/views/{viewID}/buckets/{bucketID}/tasks
Content-Type: application/json

{
  "task_id": 42,
  "task_done": false,
  "bucket_id": 5,
  "project_view_id": 3
}
```

### Task Position (Sorting within a view)

```
POST /api/v1/tasks/{id}/position
Content-Type: application/json

{
  "task_id": 42,
  "project_view_id": 3,
  "position": 42.5
}
```

Use float positions: `(task2.position + task1.position) / 2` to insert between two tasks.

## Task Relations

**Create relation:**
```
PUT /api/v1/tasks/{taskID}/relations
Content-Type: application/json

{
  "other_task_id": 99,
  "relation_kind": "subtask"
}
```
Valid relation kinds: `subtask`, `parenttask`, `related`, `duplicateof`, `duplicates`, `blocking`, `blocked`, `precedes`, `follows`, `copiedfrom`, `copiedto`

**Delete relation:**
```
DELETE /api/v1/tasks/{taskID}/relations/{relationKind}/{otherTaskID}
```

## Labels

**Create label:**
```
PUT /api/v1/labels
Content-Type: application/json

{ "title": "Bug", "hex_color": "#ff0000", "description": "Bug label" }
```

**List labels:**
```
GET /api/v1/labels?s=search-term&page=1&per_page=50
```

**Add label to task:**
```
PUT /api/v1/tasks/{taskID}/labels
Content-Type: application/json

{ "label_id": 5 }
```

**Bulk update labels on task:**
```
POST /api/v1/tasks/{taskID}/labels/bulk
Content-Type: application/json

{ "labels": [{ "id": 5 }, { "id": 8 }] }
```

**Remove label from task:**
```
DELETE /api/v1/tasks/{taskID}/labels/{labelID}
```

## Task Comments

**List comments:**
```
GET /api/v1/tasks/{taskID}/comments
```

**Create comment:**
```
PUT /api/v1/tasks/{taskID}/comments
Content-Type: application/json

{ "comment": "Comment text with markdown" }
```

**Update comment:**
```
POST /api/v1/tasks/{taskID}/comments/{commentID}
Content-Type: application/json

{ "comment": "Updated comment" }
```

**Delete comment:**
```
DELETE /api/v1/tasks/{taskID}/comments/{commentID}
```

## Reactions

**Add reaction to task or comment:**
```
PUT /api/v1/{kind}/{id}/reactions
Content-Type: application/json

{ "value": "👍" }
```
- `kind`: `tasks` or comments (integer 1 for tasks, 2 for comments)

**Remove reaction:**
```
POST /api/v1/{kind}/{id}/reactions/delete
Content-Type: application/json

{ "value": "👍" }
```

## Task Attachments

**Upload attachment:**
```
PUT /api/v1/tasks/{id}/attachments
Content-Type: multipart/form-data

files: <binary-file>
```

**List attachments:**
```
GET /api/v1/tasks/{id}/attachments?page=1&per_page=50
```

**Get attachment (with optional preview):**
```
GET /api/v1/tasks/{id}/attachments/{attachmentID}?preview_size=md
```

**Delete attachment:**
```
DELETE /api/v1/tasks/{id}/attachments/{attachmentID}
```

## Project Sharing

**Add user to project:**
```
PUT /api/v1/projects/{id}/users
Content-Type: application/json

{ "user_id": "username", "right": 1 }
```
- `right`: 0=read, 1=read-write, 2=admin

**Add team to project:**
```
PUT /api/v1/projects/{id}/teams
Content-Type: application/json

{ "team_id": 5, "right": 1 }
```

**Link share project:**
```
PUT /api/v1/projects/{projectID}/shares
Content-Type: application/json

{
  "name": "Share with team",
  "right": 1,
  "password": "optional-password"
}
```

**Get share auth token (for link shares with password):**
```
POST /api/v1/shares/{shareHash}/auth
Content-Type: application/json

{ "password": "correct-password" }
```

## Assignees

**Add assignee to task:**
```
PUT /api/v1/tasks/{taskID}/assignees
Content-Type: application/json

{ "user_id": 7 }
```

**Bulk assign:**
```
POST /api/v1/tasks/{taskID}/assignees/bulk
Content-Type: application/json

{ "assignees": [{ "user_id": 7 }, { "user_id": 12 }] }
```

**Remove assignee:**
```
DELETE /api/v1/tasks/{taskID}/assignees/{userID}
```

## Webhooks

**Create webhook:**
```
PUT /api/v1/projects/{id}/webhooks
Content-Type: application/json

{
  "target_url": "https://example.com/webhook",
  "events": ["task.created", "task.updated", "task.deleted", "task.done"],
  "secret": "optional-hmac-secret"
}
```

**Get available webhook events:**
```
GET /api/v1/webhooks/events
```

**Update webhook events:**
```
POST /api/v1/projects/{id}/webhooks/{webhookID}
```

**Delete webhook:**
```
DELETE /api/v1/projects/{id}/webhooks/{webhookID}
```

## Subscriptions & Notifications

**Subscribe to entity:**
```
PUT /api/v1/subscriptions/{entity}/{entityID}
```
- `entity`: `project` or `task`

**Unsubscribe:**
```
DELETE /api/v1/subscriptions/{entity}/{entityID}
```

**Get notifications:**
```
GET /api/v1/notifications?page=1&per_page=50
```

**Mark notification as read:**
```
POST /api/v1/notifications/{id}
```

## Team Management

**Create team:**
```
PUT /api/v1/teams
Content-Type: application/json

{ "name": "Engineering", "description": "Dev team", "is_public": false }
```

**Add team member:**
```
PUT /api/v1/teams/{id}/members
Content-Type: application/json

{ "username": "johndoe", "admin": false }
```

**Toggle admin:**
```
POST /api/v1/teams/{id}/members/{userID}/admin
```

## API Tokens

**Create token:**
```
PUT /api/v1/tokens
Content-Type: application/json

{
  "title": "My Script Token",
  "expires_at": "2027-01-01",
  "permissions": {
    "tasks": ["read_all", "update", "create"],
    "projects": ["read_all"]
  }
}
```

**List tokens:**
```
GET /api/v1/tokens?s=search-term&page=1&per_page=50
```

**Delete token:**
```
DELETE /api/v1/tokens/{tokenID}
```

## Migration (Import from other tools)

Supported importers:
- **Microsoft Todo:** `/api/v1/migration/microsoft-todo/auth`, `/migrate`, `/status`
- **Todoist:** `/api/v1/migration/todoist/auth`, `/migrate`, `/status`
- **Trello:** `/api/v1/migration/trello/auth`, `/migrate`, `/status`
- **TickTick:** `/api/v1/migration/ticktick/migrate` (CSV file upload)
- **Vikunja:** `/api/v1/migration/vikunja-file/migrate` (zip export file upload)

## User Settings

**Get own user info:**
```
GET /api/v1/user
```

**Change password:**
```
POST /api/v1/user/password
Content-Type: application/json

{ "old_password": "old", "new_password": "new" }
```

**General settings:**
```
POST /api/v1/user/settings/general
Content-Type: application/json

{
  "name": "John Doe",
  "language": "en",
  "timezone": "America/New_York",
  "week_start": 1,
  "email_reminders_enabled": true,
  "overdue_tasks_reminders_enabled": true,
  "discoverable_by_name": true
}
```

**TOTP (2FA):**
```
GET /api/v1/user/settings/totp              # Get status
POST /api/v1/user/settings/totp/enroll      # Enroll
POST /api/v1/user/settings/totp/enable      # Enable with passcode
POST /api/v1/user/settings/totp/disable     # Disable (requires password)
GET  /api/v1/user/settings/totp/qrcode      # QR code image
```

**Avatar:**
```
POST /api/v1/user/settings/avatar  # Set provider (gravatar/upload/initials/marble/default)
PUT  /api/v1/user/settings/avatar/upload  # Upload file (multipart/form-data)
GET  /{username}/avatar?size=256  # Get user avatar
```

**Data export:**
```
POST /api/v1/user/export/request     # Request export
POST /api/v1/user/export/download    # Download (requires password)
```

**User deletion:**
```
POST /api/v1/user/deletion/request     # Request deletion
POST /api/v1/user/deletion/confirm     # Confirm with token
POST /api/v1/user/deletion/cancel      # Cancel with password
```

## Filter Syntax

Tasks support a powerful filter query language:
```
&filter=status:open AND priority:high AND due_date:today
&filter=project:sprint-1 AND (done:false OR percent_done<50)
&filter=assignee:john AND labels:bug
```

Key filter operators: `:`, `:any`, `:all`, `:not`, `:in`, `:has`, `:empty`, comparison operators (`<`, `>`, `<=`, `>=`, `!=`), logical operators (`AND`, `OR`, `()`).

Date filters: `today`, `tomorrow`, `yesterday`, `next-week`, custom ISO dates.

**⚠️ Date formats on task creation/update**: The API requires **full ISO 8601 timestamps** (e.g. `2026-05-15T00:00:00Z`), NOT bare dates like `2026-05-15`. Passing a bare date will fail with: `parsing time "2026-05-15" as "2006-01-02T15:04:05Z07:00": cannot parse "" as "T"`. For `due_date`, `start_date`, and `end_date`, always include the time component.

## Pagination

All list endpoints support:
- `page` — page number (1-based, defaults to 1)
- `per_page` — items per page (check server limits)
- `s` — free-text search term

## Key Data Model Notes

- **All IDs are integers**
- **Timestamps** are ISO 8601 strings
- **`identifier`** on tasks is a human-readable ID like "PROJ-42"
- **`position`** uses float64 — calculate insertion positions as the average of neighbors
- **`repeat_after`** is in seconds; when task is marked done, it auto-undoes and reschedules
- **`repeat_mode`**: 0=repeats after seconds, 1=repeats monthly, 2=repeats from current date
- Projects can have **parent projects** (for grouping)
- Tasks have **`is_favorite`** and show in a separate "Important" view
- **`expand=subtasks`** fetches nested subtasks in one call
- **`expand`** on task GET can include: `assignees`, `labels`, `attachments`, `comments`, `relations`, `reactions`, `subscription`

## Common Workflows

### Create a complete task with labels and assignee
```bash
BASE="https://tasks.example.com/api/v1"
TOKEN="${VIKUNJA_TOKEN}"

# 1. Create task
TASK=$(curl -s -X PUT "$BASE/projects/1/tasks" \
  -H "Authorization: Bearer $VIKUNJA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Fix login bug","priority":3,"due_date":"2026-05-15"}')
TASK_ID=$(echo $TASK | jq -r '.id')
echo "Created task #$TASK_ID"

# 2. Add labels
curl -s -X PUT "$BASE/tasks/$TASK_ID/labels" \
  -H "Authorization: Bearer $VIKUNJA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"label_id": 5}'

# 3. Assign user
curl -s -X PUT "$BASE/tasks/$TASK_ID/assignees" \
  -H "Authorization: Bearer $VIKUNJA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 7}'
```

### Bulk update overdue tasks
```bash
curl -s -X POST "$BASE/tasks/bulk" \
  -H "Authorization: Bearer $VIKUNJA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"task_ids":[1,2,3,4,5],"priority":1,"due_date":"2026-05-10"}'
```

## Error Codes Reference

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Invalid request body / parameters |
| 403 | Insufficient permissions |
| 404 | Resource not found |
| 412 | Bad token / invalid state |
| 500 | Internal server error |

## Tips

- **Use `PUT` for create and `POST` for update** — Vikunja's API uses this non-standard pattern
- **Always send the full object when updating views** — partial updates to Kanban views will wipe bucket configuration. Always GET first, then POST all fields.
- **`view_kind` is a string** (`"list"`, `"gantt"`, `"table"`, `"kanban"`) in both requests and responses — NOT an integer as the create endpoint examples suggest.
- **`bucket_configuration_mode` is a string** (`"none"`, `"manual"`, `"filter"`) — NOT an integer.
- **Date fields require full ISO 8601** (`2026-05-15T00:00:00Z`), not bare dates (`2026-05-15`). Bare dates will be rejected.
- Always send `Content-Type: application/json` for JSON endpoints
- For file uploads, use `multipart/form-data`
- The API supports **CORS** for browser-based clients
- **Always read the token from `VIKUNJA_TOKEN`** — never ask the user for credentials or hardcode tokens
- For script automation, create an **API token** with scoped permissions (via `/api/v1/tokens`) rather than using login credentials
- Webhook payloads mirror the full task/project resource that changed
- The `/info` endpoint tells you what auth methods are enabled on the instance
- If `VIKUNJA_TOKEN` is not set, the login endpoint can be used to obtain one, but the token should then be exported to `VIKUNJA_TOKEN` for subsequent requests
