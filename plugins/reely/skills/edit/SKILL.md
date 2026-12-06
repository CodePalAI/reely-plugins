---
name: edit
description: Change a reel in Reely's studio before rendering it, such as the captions' style or words, the opening title, music, voice-over, B-roll, elements, trims, cut pauses, effects or a saved style. Use when they ask to change how a reel looks or sounds, or write לשנות כתוביות, מוזיקה, קריינות, לקצר, סגנון.
---

Change this reel: $ARGUMENTS

1. **Find it.** `list_videos` (newest first) or the id the person gives. If it is still processing, `wait_for` with `kind` `video`.
2. **Read the edit.** Call `get_reel_edit`: it gives the `edit_version`, the current look, and what is said line by line with word indexes.
3. **Pick the looks.** For a style, music mood, title look, grade, effect, recipe or a saved style, take the ids from `list_styles`; for a voice, `list_voices`. Show the person the two or three that fit and let them choose.
4. **Change it.** Call `edit_reel` with the `edit_version` and the operations. Word operations name the line's `from`/`to` and its exact text as `expect`. On a conflict, read the edit again and redo the change.
5. **Show it.** Tell the person what changed and the new price that `edit_reel` returns. Rendering is `/reely:reel` step 4 onwards: `estimate_render`, a clear yes to the exact amount, then `create_render`.

Editing is free; only the render costs money. Answer in the person's language.
