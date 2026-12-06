---
name: reel
description: Make a vertical reel with captions and an opening title from a video in Hebrew, English, Russian or Arabic, in the person's own Reely account, priced before anything is charged. Use when they ask for a reel, a short, a TikTok or a story from a video file or a link, or write ריל, רילס, סרטון קצר, כתוביות לסרטון.
---

Make a reel from: $ARGUMENTS

Reely's tools come from this plugin's `reely` MCP server. If they aren't available, Reely isn't connected yet: in Claude Code, run `/mcp`, choose `plugin:reely:reely` and sign in; in Claude on the web or desktop, connect Reely in the plugin's connectors. Then try again.

1. **Get the video in.**
   - A file on this computer (up to 500 MB, MP4, MOV or WebM): if you have Reely's `start_upload` tool, call it with the file's name, size in bytes and type, run the exact command in the answer to send the file (don't rewrite it), then call `finish_upload` with the upload's id, and with its `language` (`he`, `en`, `ru` or `ar`) when the person says what it's spoken in; without it Reely listens for one of the four, and keeps Hebrew when it isn't sure. If you don't have it, ask for a link to the file instead (below), or ask the person to upload it at app.reely.co.il and then find it with `list_videos`.
   - A link (Google Drive, Dropbox or OneDrive set to "anyone with the link", or a direct link to the file): call `import_from_link`, with its `language` (`he`, `en`, `ru` or `ar`) when the person says what it's spoken in, then `wait_for` with `kind` `import` and its id until it is done. Without a `language`, Reely listens for the language of a video of up to 4 minutes, and keeps Hebrew when it isn't sure. If it turns out to be a long recording (over 4 minutes), carry on with `/reely:clips` instead.
   - Neither: ask which video, by path or by link.
2. **Wait until it's ready.** Call `wait_for` with `kind` `video` and the video's id: one call waits up to 45 seconds and reports progress. While `done` is false, say it is still working and call it again; don't poll `get_video` in a loop. If it heard the wrong language (its `language` isn't the one the person speaks), say that words fixed by hand will be lost, call `change_spoken_language` with the right one (free, up to 3 times a video; once they're used up it refuses for good, so don't retry) and call `wait_for` for the video again; without that tool, ask the person to set "שפת הדיבור" in Reely's studio. Show the opening titles it suggests (`hook_suggestions`) and ask which one to use, or theirs, or none.
3. **Shape it, if asked.** To change the captions' style, the title's look, music, voice-over, B-roll, trims or cuts before rendering, call `get_reel_edit`, then `edit_reel` with its `edit_version`; `list_styles` gives the ids.
4. **Price it.** Call `estimate_render` and tell the person the price exactly as `formatted` gives it (for example ₪12.40). Stop and wait for a clear yes to that price.
5. **Render.** Call `create_render` with the agreed `amount_agorot` as `expected_amount_agorot`, and the chosen title as `hook`. If the answer says the price changed, nothing was charged: show the new price and ask again. If it says the balance is short, call `get_top_up_link` with the shortfall and send the person the link: you never pay for them.
6. **Deliver.** Call `wait_for` with `kind` `render` and the render's id until `done` is true, then give the `download_url` (valid for 24 hours) and the `post_text`. Where you can run commands, offer to save the MP4 here with `curl -L -o "<name>.mp4" "<download_url>"`. Offer the other shapes (`make_formats`, free) and the captions file (`/reely:captions`).

Never spend without a yes to the exact amount. A failed render costs nothing. Answer in the person's language: most Reely users write Hebrew.
