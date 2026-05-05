## POST https://api.codetorch.net/v1/auth/login

Pass JSON, e.g.
`{"identifier":"CodeTorch","password":"[your password here]"}`

This returns something like:
`{"access_token":"abcdefghijklmnop...","achievement_progress_gained":null}`

**Keep the access_token!**  You need it to send requests. It is also set as the `refresh_token` cookie under the `.codetorch.net` domain.