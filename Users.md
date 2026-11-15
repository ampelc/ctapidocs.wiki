# CodeTorch API Documentation

This document outlines the API endpoints, request examples, and JSON response structures discovered via cURL interactions with the CodeTorch platform (`codetorch.net`).

---

## 1. Get User Comments

Retrieves a paginated list of comments made by a specific user, including replies, reactions, and metadata.

* **Endpoint:** `GET /v1/comments/users/{username}`
* **Example Request:**
  ```bash
  curl "https://api.codetorch.net/v1/comments/users/Thunderstorm?limit=1&offset=0&reply_limit=2"
  ```

### Query Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `limit` | Integer | The maximum number of root comments to return. |
| `offset` | Integer | The pagination offset for comments. |
| `reply_limit` | Integer | The maximum number of replies to include per comment. |

### Response Structure (JSON Array)
```json
[
  {
    "id": 876679,
    "timestamp": "2026-11-15T17:12:49.252603Z",
    "user_sent": "Thunderstorm",
    "message": "<p>Testing</p>",
    "message_user_info": {
      "pfp": "/Assets/DPFP.webp",
      "display_name": "CodeTorch user",
      "font": "Arimo",
      "color": "#808080",
      "signature": null
    },
    "is_pinned": false,
    "is_edited": false,
    "edited_at": null,
    "is_correct": false,
    "reactions": [
      {
        "emoji": "thumbs_up",
        "count": 1,
        "user_reacted": false
      }
    ],
    "replies": [
      {
        "id": 876680,
        "timestamp": "2026-11-15T17:12:51.926890Z",
        "user_sent": "Thunderstorm",
        "message": "<a href=\"/users/Thunderstorm\" class=\"comment-mention\">@Thunderstorm</a> <p>Reply</p>",
        "message_user_info": {
          "pfp": "/Assets/DPFP.webp",
          "display_name": "CodeTorch user",
          "font": "Arimo",
          "color": "#808080",
          "signature": null
        },
        "is_pinned": false,
        "is_edited": false,
        "edited_at": null,
        "is_correct": false,
        "reactions": [],
        "replies": [],
        "has_replies": false,
        "has_more_replies": false,
        "project_id": null,
        "profile_username": null,
        "post_id": null,
        "location_url": null
      }
    ],
    "has_replies": true,
    "has_more_replies": false,
    "project_id": null,
    "profile_username": null,
    "post_id": null,
    "location_url": null
  }
]
```

---

## 2. Get User Projects

Retrieves a list of projects created or owned by a specific user, sorted by parameters like recent edits.

* **Endpoint:** `GET /v1/users/{username}/projects`
* **Example Request:**
  ```bash
  curl "https://api.codetorch.net/v1/users/Thunderstorm/projects?sort=edited&offset=0&limit=24"
  ```

### Query Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `sort` | String | Sorting criteria (e.g., `edited`). |
| `offset` | Integer | Pagination offset. |
| `limit` | Integer | Maximum number of projects to return. |

### Response Structure (JSON Object)
```json
{
  "projects": [
    {
      "id": 307718,
      "title": "TFH Memes Part 1",
      "thumbnail": "/Assets/ImgNotLoadedProject.webp",
      "creator": "Thunderstorm",
      "creator_pfp": "/Assets/DPFP.webp",
      "collaborator_pfps": [],
      "project_type": "blocks"
    },
    {
      "id": 307716,
      "title": "the secret to making cookie clicker 2",
      "thumbnail": "/Assets/ImgNotLoadedProject.webp",
      "creator": "Thunderstorm",
      "creator_pfp": "/Assets/DPFP.webp",
      "collaborator_pfps": [],
      "project_type": "blocks"
    },
    {
      "id": 307715,
      "title": "Scratch in Ohio be like...",
      "thumbnail": "/Assets/ImgNotLoadedProject.webp",
      "creator": "Thunderstorm",
      "creator_pfp": "/Assets/DPFP.webp",
      "collaborator_pfps": [],
      "project_type": "blocks"
    },
    {
      "id": 307717,
      "title": "iceberg [WIP]",
      "thumbnail": "/Assets/ImgNotLoadedProject.webp",
      "creator": "Thunderstorm",
      "creator_pfp": "/Assets/DPFP.webp",
      "collaborator_pfps": [],
      "project_type": "blocks"
    },
    {
      "id": 307714,
      "title": "Scratch (switch port mockup)",
      "thumbnail": "/Assets/ImgNotLoadedProject.webp",
      "creator": "Thunderstorm",
      "creator_pfp": "/Assets/DPFP.webp",
      "collaborator_pfps": [],
      "project_type": "blocks"
    }
  ],
  "next_offset": null
}
```

---

## 3. Get User Profile

Retrieves comprehensive profile metadata for a user, including social links, follower counts, bio information, and a preview of recent projects.

* **Endpoint:** `GET /v1/users/{username}`
* **Example Request:**
  ```bash
  curl 'https://api.codetorch.net/v1/users/Thunderstorm' \
    --compressed \
    -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:159.0) Gecko/20100101 Firefox/159.0' \
    -H 'Accept: */*' \
    -H 'Referer: https://codetorch.net/' \
    -H 'Origin: https://codetorch.net'
  ```

### Response Structure (JSON Object)
```json
{
  "id": 15977,
  "username": "Thunderstorm",
  "display_name": "CodeTorch user",
  "pfp": "/Assets/DPFP.webp",
  "color": "#808080",
  "font": "Arimo",
  "verified": false,
  "can_comment": true,
  "about_me": "<p>kit is by  <user-chip username=\"LPGAMEZZYT\"></user-chip></p><p>main: <user-chip username=\"amp\"></user-chip></p>",
  "cover": "Special10",
  "backdrop": "/Assets/default_user_backdrop.webp",
  "cover_settings": null,
  "backdrop_settings": null,
  "special_info": null,
  "followers_count": 59,
  "following_count": 243,
  "mutual_followers_preview": [],
  "mutual_followers_count": 0,
  "projects": [
    {
      "id": 307718,
      "title": "TFH Memes Part 1",
      "thumbnail": "/Assets/ImgNotLoadedProject.webp",
      "creator": "Thunderstorm",
      "creator_pfp": "/Assets/DPFP.webp",
      "collaborator_pfps": [],
      "project_type": "blocks"
    }
  ],
  "social_media_links": {
    "link": "https://google.com",
    "scratch": null,
    "twitter": null,
    "youtube": "YouTube",
    "facebook": null,
    "linkedin": null,
    "instagram": null
  },
  "pinned_achievements": [],
  "pinned_project_ids": [290350],
  "last_active_at": null,
  "is_banned": false,
  "is_premium": false,
  "pro_number": null,
  "has_custom_profile_page": false,
  "nameplate": null,
  "profile_effect": null,
  "avatar_decoration": null,
  "profile_texture_pack": null,
  "gift_ribbon": null,
  "gifts_given_count": 0,
  "viewer_is_blocking": false
}
```