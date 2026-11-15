# CodeTorch Search API Reference

* **Base Endpoint:** `GET [https://api.codetorch.net/v1/search](https://api.codetorch.net/v1/search)`
* **Description:** Performs a flexible search across the CodeTorch platform, allowing global discovery or targeted filtering by entity types (projects, users, collections, forum topics, and social posts). It also provides pagination metadata, platform-wide feature usage statistics, and active community events.

---

## 1. Request Specification

### Query Parameters

| Parameter | Type | Required / Optional | Description |
| --- | --- | --- | --- |
| `q` | `string` | **Required** | The search query string (e.g., keyword, search term, or handle). |
| `offset` | `integer` | Optional (default: `0`) | The number of result items to skip for pagination. |
| `limit` | `integer` | Optional (default: `21`) | The maximum number of search results to return per page. |
| `filter_type` | `string` | Optional | Narrows search results to a specific entity type (see table below). |

### Supported `filter_type` Values

| Value | Target Entity Type |
| --- | --- |
| `p` | Projects (`type: "project"`) |
| `u` | Users (`type: "user"`) |
| `c` | Collections (`type: "collection"`) |
| `topic` | Forum Topics (`type: "forum_topic"`) |
| `post` | Community Posts (`type: "post"`) |

### Standard Headers

```http
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:159.0) Gecko/20100101 Firefox/159.0
Accept: */*
Origin: https://codetorch.net
Referer: https://codetorch.net/
Connection: keep-alive

```

---

## 2. Response Root Structure

When executing a search without filters (or retrieving general platform metadata), the JSON response includes global supplementary blocks:

```json
{
  "results": [...],
  "total_hits": 1000,
  "offset": 0,
  "limit": 21,
  "events": [...],
  "uses": [...],
  "discussions": { ... }
}

```

### Root Fields

* `results` (`array`): A list of polymorphic resource objects matching the query.
* `total_hits` (`integer`): Total matching records available platform-wide.
* `offset` (`integer`): Current pagination offset.
* `limit` (`integer`): Current page limit.
* `events` (`array`): List of active/completed community events/contests (returned on global searches).
* `uses` (`array`): Breakdown of platform feature usage counts (returned on global searches).
* `discussions` (`object` or `null`): Global platform discussion counters (`posts`, `topics`).

---

## 3. Result Object Schemas by Type

Depending on the search query or `filter_type`, items inside the `results` array map to one of the following schemas:

### A. Project (`type: "project"`)

* `id` (`integer`): Unique project identifier.
* `type` (`string`): `"project"`
* `project_type` (`string`): Development framework/engine (e.g., `"blocks"`).
* `title` (`string`): Title of the project.
* `thumbnail` (`string`): URL to the project preview thumbnail.
* `creator_username` (`string`): Handle of the creator.
* `creator_pfp` (`string`): Profile picture URL of the creator.
* `collaborator_pfps` (`array` of strings): Profile picture URLs of project collaborators.

### B. User (`type: "user"`)

* `id` (`integer`): Unique user identifier.
* `type` (`string`): `"user"`
* `username` (`string`): Unique account handle.
* `display_name` (`string`): Public display name.
* `pfp` (`string`): Profile picture URL or asset path.
* `backdrop` (`string`): Profile banner image (URL or asset path).
* `color` (`string`): Accent color theme (hex code or CSS gradient).
* `font` (`string`): Preferred font style.
* `is_premium` (`boolean`): Whether the user holds an active CodeTorch Pro subscription.
* *Optional / Premium Fields:* `nameplate`, `profile_effect`, `avatar_decoration`.

### C. Collection (`type: "collection"`)

* `id` (`integer`): Unique collection identifier.
* `type` (`string`): `"collection"`
* `name` (`string`): Name of the collection.
* `thumbnail` (`string`): URL to the collection thumbnail image.

### D. Forum Topic (`type: "forum_topic"`)

* `id` (`integer`): Unique topic identifier.
* `type` (`string`): `"forum_topic"`
* `title` (`string`): Title of the forum discussion.
* `is_pinned` (`boolean`): Whether the topic is pinned.
* `is_locked` (`boolean`): Whether the topic is locked against replies.
* `is_resolved` (`boolean`): Whether the topic has been marked resolved.
* `views_count` (`integer`): Total view count.
* `reply_count` (`integer`): Total reply count.
* `last_post_at` (`string` - ISO 8601): Timestamp of the last reply.
* `created_at` (`string` - ISO 8601): Creation timestamp.
* `creator` (`object`): Author metadata (`username`, `display_name`, `pfp`, `is_premium`, `forum_post_count`).
* `tags` (`array` of strings): Associated tags.
* `category_id` (`integer`): Board/category ID.
* `category_name` (`string`): Board/category name.
* `snippet` (`string`): Text snippet/preview of the opening post.

### E. Social Post (`type: "post"`)

* `id` (`integer`): Internal post ID.
* `uuid` (`string` - UUID): Public unique identifier.
* `author` (`object`): Author metadata (`username`, `display_name`, `pfp`, `is_premium`).
* `post_type` (`string`): Format of the post (e.g., `"text"`, `"photo"`, `"poll"`).
* `text_content` (`string`): HTML-formatted body content.
* `media_urls` (`array` or `null`): Attached media files.
* `created_at` (`string` - ISO 8601): Creation timestamp.
* **Engagement:** `loves_count`, `reposts_count`, `comments_count`, `votes_count`.
* **State:** `comments_disabled`, `is_loved`, `is_reposted`, `is_pinned`, `is_edited`.
* **Poll Data** (if `post_type: "poll"`): Includes `poll_data` (`options`, `expires_at`, `multi_select`) and `poll_results` (`counts`, `total`, `voters`).

---

## 4. Example Request (cURL)

```bash
curl -X GET "https://api.codetorch.net/v1/search?q=mario&offset=0&limit=10&filter_type=p" \
  -H "Origin: https://codetorch.net" \
  -H "Referer: https://codetorch.net/"

```