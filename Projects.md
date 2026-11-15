# CodeTorch (CT) API Documentation

This documentation covers the endpoints, data structures, and examples for interacting with CodeTorch projects and comments.

## Base URL

```text
https://api.codetorch.net/v1

```

---

## Projects

### Get Project

Retrieves detailed information about a specific project by its ID.

* **URL:** `/projects/{id}`
* **Method:** `GET`
* **URL Parameters:**
* `id` (integer) - The unique identifier of the project.



#### Response Schema

* `id` (integer): Unique project ID.
* `title` (string): Title of the project.
* `description` (array): List of project descriptions/sections.
* `uuid` (string): Unique UUID for the project.
* `thumbnail` (string): Path or URL to the project's thumbnail image.
* `project_type` (string): The type of project (e.g., `"blocks"`).
* `creator_pfp` (string): Profile picture URL of the project creator.
* `is_mature` (boolean): Flag indicating if the content is mature.
* `access_type` (integer): Access permissions level.
* `edit_ts` (string/timestamp): ISO 8601 timestamp of the last edit.
* `views_count` (integer): Total views.
* `loves_count` (integer): Total loves.
* `likes_count` (integer): Total likes.
* `collaborators` (array): List of project collaborators.
* `author` (object): Metadata regarding the project author (`username`, `display_name`, `pfp`, etc.).

#### Example Request

```http
GET https://api.codetorch.net/v1/projects/349510

```

#### Example Response

```json
{
  "id": 349510,
  "title": "Untitled Block Project",
  "description": [{"name": "About", "content": ""}],
  "uuid": "c9088295-875c-4aa3-8c2f-50b1dae7fca0",
  "thumbnail": "/Assets/ImgNotLoadedProject.webp",
  "project_type": "blocks",
  "creator_pfp": "https://assets.codetorch.net/pfp/bac52b0f-7961-467e-afb3-fe4234a58634.webp",
  "is_mature": false,
  "access_type": 0,
  "edit_ts": "2026-11-15T18:44:35.102333Z",
  "views_count": 0,
  "loves_count": 0,
  "likes_count": 0,
  "author": {
    "username": "amp",
    "display_name": "Apple Cat",
    "pfp": "https://assets.codetorch.net/pfp/bac52b0f-7961-467e-afb3-fe4234a58634.webp",
    "is_premium": true
  }
}

```

---

## Comments

### Get Project Comments

Retrieves a paginated list of comments associated with a specific project, including nested replies.

* **URL:** `/comments/projects/{id}`
* **Method:** `GET`
* **URL Parameters:**
* `id` (integer) - The unique identifier of the project.


* **Query Parameters:**
* `limit` (integer) - Maximum number of top-level comments to return (default is typically 15).
* `offset` (integer) - Pagination offset.
* `reply_limit` (integer) - Maximum number of nested replies to return per comment.



#### Response Schema (Array of Comment Objects)

* `id` (integer): Unique comment ID.
* `timestamp` (string): ISO 8601 timestamp of when the comment was posted.
* `user_sent` (string): Username of the comment sender.
* `message` (string): HTML-formatted content of the comment message.
* `message_user_info` (object): User profile details of the sender (`pfp`, `display_name`, `is_premium`, etc.).
* `is_pinned` (boolean): Whether the comment is pinned.
* `is_edited` (boolean): Whether the comment has been edited.
* `reactions` (array): List of reactions and counts associated with the comment.
* `replies` (array): List of nested reply comment objects.

#### Example Request

```http
GET https://api.codetorch.net/v1/comments/projects/349510?limit=15&offset=0&reply_limit=2

```

#### Example Response

```json
[
  {
    "id": 877059,
    "timestamp": "2026-11-15T18:45:38.645138Z",
    "user_sent": "amp",
    "message": "<p>a</p>",
    "message_user_info": {
      "pfp": "https://assets.codetorch.net/pfp/bac52b0f-7961-467e-afb3-fe4234a58634.webp",
      "display_name": "Apple Cat",
      "is_premium": true,
      "nameplate": "midnight",
      "avatar_decoration": "glow_ring"
    },
    "is_pinned": false,
    "is_edited": false,
    "reactions": [
      {
        "emoji": "thumbs_up",
        "count": 1,
        "user_reacted": true
      }
    ],
    "replies": [
      {
        "id": 877060,
        "timestamp": "2026-11-15T18:45:43.237723Z",
        "user_sent": "amp",
        "message": "<a href=\"/users/amp\" class=\"comment-mention\">@amp</a> <p>test</p>",
        "message_user_info": {
          "pfp": "https://assets.codetorch.net/pfp/bac52b0f-7961-467e-afb3-fe4234a58634.webp",
          "display_name": "Apple Cat",
          "is_premium": true
        },
        "reactions": [],
        "replies": [],
        "has_replies": false
      }
    ],
    "has_replies": true
  }
]

```