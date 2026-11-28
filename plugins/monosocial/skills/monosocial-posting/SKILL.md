---
name: monosocial-posting
description: Use when preparing, scheduling, publishing or checking MonoSocial social media posts through the monosocial MCP tools.
---

# Posting with MonoSocial

1. Call `list_brands`, then `list_accounts` for the brand. Use only accounts of that
   brand. If the brand or an account is ambiguous, ask before drafting.
2. Media: `import_media_from_url` with a public Google Drive or Dropbox link
   (`kind: "video"` for the MP4, `kind: "cover_image"` for a cover). Reuse the same
   `requestId` while it reports `stage: "importing"`.
3. Draft with `create_video_draft` (one brand, several accounts, optional
   `coverAssetId` and Instagram collaborators) or `create_draft` for text.
4. Read `get_post_status` and show the user the brand, every account
   (network and handle), the text, the cover and the time. Times are Europe/Istanbul;
   the default posting time is 17:00 Turkey time unless the user says otherwise.
5. Only after the user approves, call `schedule_post` or `publish_post` with the
   current `revision` and `confirm: { brandName, accounts: [{ network, handle }] }`.
6. Report each account's `stage` exactly. Only `published` means the post is live;
   `saved`, `scheduled`, `queued` and `processing` are not live, `unverified` must be
   checked on the platform before any retry.
