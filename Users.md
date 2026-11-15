## GET `api.codetorch.net/v1/users/[USERNAME]`

Example: 
```
{
    "id": 1,
    "username": "CodeTorchUser",
    "display_name": "User",
    "pfp": "https://assets.codetorch.net/pfp/7283681a-30c3-44d5-a4c3-1c5fdb3fac68.webp",
    "color": "#444444",
    "font": "Quicksand",
    "verified": true,
    "can_comment": true,
    "about_me": "<p>A CodeTorch user.</p>",
    "cover": "Special",
    "backdrop": "DefaultBackdrop",
    "backdrop_settings": {
        "background1": "#000000",
        "background2": "#ffffff",
        "blending": "overlay",
        "blob1": "#cccccc",
        "blobSize": 40
    },
    "special_info": "Sample",
    "followers_count": 100,
    "following_count": 50,
    "mutual_followers_preview": [],
    "mutual_followers_count": 5,
    "projects": [
        {
            "id": 1001,
            "title": "Sample Project One",
            "thumbnail": "https://example.com/path/to/thumbnail.webp",
            "creator": "user_handle",
            "creator_pfp": "https://example.com/path/to/avatar.webp",
            "collaborator_pfps": [],
            "project_type": "blocks"
        },
        {
            "id": 1002,
            "title": "Sample Project Two",
            "thumbnail": "/Assets/ImgNotLoadedProject.webp",
            "creator": "user_handle",
            "creator_pfp": "https://example.com/path/to/avatar.webp",
            "collaborator_pfps": [],
            "project_type": "code"
        }
    ],
    "social_media_links": {
        "link": "https://codetorch.net",
        "scratch": "Titanium01",
        "twitter": "CodeTorchNET",
        "youtube": "CodeTorchNET",
        "facebook": "CodeTorchNET",
        "linkedin": "CodeTorchNET",
        "instagram": "CodeTorchNET"
    },
    "pinned_achievements": [],
    "pinned_project_ids": [
        1001,
        1002
    ],
    "last_active_at": null,
    "is_banned": false,
    "is_premium": true,
    "pro_number": 1,
    "has_custom_profile_page": false,
    "nameplate": "standard",
    "profile_effect": "none",
    "avatar_decoration": "none",
    "profile_texture_pack": null,
    "gift_ribbon": null,
    "gifts_given_count": 0,
    "viewer_is_blocking": false
}
```