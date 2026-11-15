Here is the updated Markdown documentation covering both user posts and normal posts (individual post lookups), complete with endpoints, request examples, and full JSON schemas for both.

---

# CodeTorch Posts API Documentation

Base URL: `[https://api.codetorch.net/v1](https://api.codetorch.net/v1)`

---

## 1. Get User Posts

Retrieves a paginated list of posts authored by a specific user profile.

* **Endpoint:** `GET /posts/users/{username}`
* **Example Request:**
```bash
curl "https://api.codetorch.net/v1/posts/users/CodeTorch?limit=1&offset=0"

```



### Path Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `username` | String | The handle of the user whose posts you want to retrieve (e.g., `CodeTorch`). |

### Query Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `limit` | Integer | Maximum number of posts to return in a single page (e.g., `1`). |
| `offset` | Integer | Number of posts to skip for pagination (e.g., `0`). |

### Response Body (`200 OK`)

Returns a JSON array containing post objects belonging to the specified user:

```json
[
  {
    "id": 75845,
    "uuid": "81d2572c-c493-41de-8c8c-0b3226c35486",
    "author": {
      "username": "CodeTorch",
      "display_name": "CodeTorch",
      "pfp": "https://assets.codetorch.net/pfp/7283681a-30c3-44d5-a4c3-1c5fdb3fac68.webp",
      "is_premium": true
    },
    "post_type": "text",
    "text_content": "<p>Hello everybody, <strong>I need your help</strong></p><p></p><p>I want CodeTorch to actually work, every single time. so i want to hear EVERY bug and EVERY complaint you have...</p>",
    "media_urls": null,
    "created_at": "2026-11-09T04:46:40.285659Z",
    "loves_count": 52,
    "reposts_count": 28,
    "comments_count": 229,
    "votes_count": 0,
    "comments_disabled": false,
    "is_loved": null,
    "is_reposted": null,
    "is_pinned": true,
    "is_edited": false,
    "edited_at": null,
    "poll_data": null,
    "poll_results": null,
    "user_vote": null,
    "user_votes": null,
    "topic_id": null,
    "reposted_post": null
  }
]

```

---

## 2. Get Single Post by ID (Normal Posts)

Retrieves the full details of a specific individual post by its unique numeric ID (supports text posts, polls, and interactive post structures).

* **Endpoint:** `GET /posts/{id}`
* **Example Request:**
```bash
curl "https://api.codetorch.net/v1/posts/1"

```



### Path Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | Integer | The unique numerical identifier of the target post (e.g., `1`). |

### Response Body (`200 OK`)

Returns a single JSON post object. Below is an example of a poll post retrieved directly via its ID:

```json
{
  "id": 1,
  "uuid": "33800c73-3a5b-42c7-aa17-f3e6b83778e6",
  "author": {
    "username": "CodeTorch",
    "display_name": "CodeTorch",
    "pfp": "https://assets.codetorch.net/pfp/7283681a-30c3-44d5-a4c3-1c5fdb3fac68.webp",
    "is_premium": true
  },
  "post_type": "poll",
  "text_content": "First Post!\r\nwhich is better?",
  "media_urls": null,
  "created_at": "2025-11-11T07:43:49.519488Z",
  "loves_count": 32,
  "reposts_count": 5,
  "comments_count": 144,
  "votes_count": 97,
  "comments_disabled": false,
  "is_loved": null,
  "is_reposted": null,
  "is_pinned": false,
  "is_edited": false,
  "edited_at": null,
  "poll_data": {
    "options": [
      "CodeTorch",
      "Scratch"
    ],
    "expires_at": "2025-12-11T07:43:49.496405"
  },
  "poll_results": {
    "counts": [
      43,
      12
    ],
    "total": 55,
    "voters": 55
  },
  "user_vote": null,
  "user_votes": null,
  "topic_id": null,
  "reposted_post": null
}

```

---

## Data Schema Reference

### Author Object (`author`)

* `username` (`string`): Handle of the post author.
* `display_name` (`string`): Public display name.
* `pfp` (`string`): URL pointing to the user's profile picture asset.
* `is_premium` (`boolean`): Whether the author has a premium account status.

### Post Object Structure

* `id` (`integer`): Unique sequential post ID.
* `uuid` (`string`): Globally unique UUID for the post.
* `author` (`object`): Nested author details object.
* `post_type` (`string`): Type classification (e.g., `"text"`, `"poll"`).
* `text_content` (`string`): Body text of the post (may include HTML tags or line breaks).
* `media_urls` (`array` | `null`): Array of attached media URLs or `null` if none.
* `created_at` (`string`): ISO 8601 timestamp of creation.
* `loves_count` (`integer`): Total reaction/love count.
* `reposts_count` (`integer`): Total share/repost count.
* `comments_count` (`integer`): Total comment count.
* `votes_count` (`integer`): Total vote count (populated for poll posts).
* `comments_disabled` (`boolean`): Whether comments are locked/disabled.
* `is_pinned` (`boolean`): Whether the post is pinned to a profile.
* `is_edited` (`boolean`): Whether the post has been updated after publishing.
* `edited_at` (`string` | `null`): Timestamp of the edit, or `null`.
* `poll_data` (`object` | `null`): Contains poll `options` array and `expires_at` timestamp.
* `poll_results` (`object` | `null`): Contains vote `counts`, `total` votes, and unique `voters`.