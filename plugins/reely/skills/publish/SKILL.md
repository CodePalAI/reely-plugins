---
name: publish
description: Post or schedule a finished Reely reel or carousel to the person's Instagram, TikTok, Facebook or YouTube, and read how their posts did. Use when they ask to post, publish, schedule or queue a reel, or how their posts are doing, or write לפרסם, לתזמן, באינסטגרם, בטיקטוק, איך הפוסטים.
---

Publish: $ARGUMENTS

1. **The reel.** Find a finished render (`list_videos`, then `get_video`: a render with status `done`), or a carousel exported with `export_carousel`.
2. **Where.** Call `list_social_accounts`. If the network they want isn't connected, send them to https://app.reely.co.il/connections to connect it; you can't connect it for them.
3. **When and what.** Agree the time (on their clock, for example 2026-12-08T19:00), or the brand's next slot (`queue`), or now; and the caption (the render's `post_text` is a good start). A reel goes to TikTok for everyone: say so.
4. **Confirm.** Tell them the accounts, the time and the caption, and wait for a clear yes: what goes out is public. A draft needs no yes.
5. **Post.** Call `create_post`. Then `wait_for` with `kind` `post` to see it go out, or show `get_post` for a scheduled one. To change or cancel it, `update_post` or `delete_post`.
6. **How it did.** `get_insights` gives the last 7, 30 or 90 days, each post's numbers and the best times to post.

Posting is free. Answer in the person's language.
