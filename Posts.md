# CodeTorch User Posts API Documentation

Base URL: `[https://api.codetorch.net/v1](https://api.codetorch.net/v1)`

## Get User Posts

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

---

### Response Body (`200 OK`)

Returns a JSON array containing post objects belonging to the specified user.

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
    "text_content": "<p>Hello everybody, <strong>I need your help</strong></p><p></p><p>I want CodeTorch to actually work, every single time. so i want to hear EVERY bug and EVERY complaint you have, even the tiny ones and the &#34;it&#39;s probably just me&#34; bugs/complaints (because no one ever bothers to report them).</p><p></p><p>Please answer this post with all your complaints and bugs, and if you see another bug you also encountered react or reply to that bug so I can know which ones are most common.</p><p></p><p>To make it possible for me to reproduce/fix them, if possible please include: </p><p>1. what you were doing</p><p>2. what happened vs what you expected</p><p>3. the project link if there is one</p><p>4. a screenshot</p><p></p><p>No report is too small or too &#34;dumb&#34;. i&#39;ll read all of them and i&#39;ll fix as many as possible in the next couple updates.</p>",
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

## User Post Schema Reference

Each object inside the user posts array contains the following properties:

### Author Object (`author`)

* `username` (`string`): The handle of the post author.
* `display_name` (`string`): The public display name of the author.
* `pfp` (`string`): Direct asset URL to the author's profile picture.
* `is_premium` (`boolean`): Indicates whether the author holds premium status.

### Post Attributes

* `id` (`integer`): Unique sequential identifier for the post.
* `uuid` (`string`): Unique UUID for the post.
* `author` (`object`): The profile details of the user who authored the post.
* `post_type` (`string`): The format classification of the post (e.g., `"text"`, `"poll"`).
* `text_content` (`string`): The body text of the post, formatted with HTML tags.
* `media_urls` (`array` | `null`): Collection of attached media URLs, if any.
* `created_at` (`string`): ISO 8601 timestamp marking when the post was created.
* `loves_count` (`integer`): Total number of loves/likes received.
* `reposts_count` (`integer`): Total number of times the post has been shared.
* `comments_count` (`integer`): Total number of comments on the post.
* `votes_count` (`integer`): Total votes cast (applicable if the post is a poll).
* `comments_disabled` (`boolean`): Flag indicating if comments are turned off.
* `is_pinned` (`boolean`): Flag indicating if the post is pinned to the top of the user's profile.
* `is_edited` (`boolean`): Flag indicating if the post has been modified.
* `edited_at` (`string` | `null`): Timestamp of the last edit, or `null` if unedited.
* `poll_data` (`object` | `null`): Configuration and options for poll-type posts.
* `poll_results` (`object` | `null`): Aggregated vote counts and total voters for polls.