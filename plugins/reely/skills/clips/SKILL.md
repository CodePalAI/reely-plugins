---
name: clips
description: Find the strongest moments of a long recording (a lecture, podcast, webinar or interview, up to 2 hours) and turn the chosen ones into reels with Reely. Use when the person wants clips, highlights or reels from a long video, or writes רגעים מהרצאה, קטעים מפודקאסט, לחתוך סרטון ארוך.
---

Long recording: $ARGUMENTS

If `estimate_clip_analysis` and `analyze_clip` aren't among your tools, long recordings aren't open on this account yet: say so, and offer `/reely:reel` for a video of up to 4 minutes.

Reely analyzes a long recording in the language spoken in it: Hebrew, English, Russian or Arabic. Pass the language on when the person says it, ask them when Reely isn't sure, and never choose it for them.

1. **Get it in.** Long recordings come in by link: call `import_from_link` with a Google Drive, Dropbox or OneDrive link set to "anyone with the link", or a direct link to the file (YouTube and Instagram links are refused), and with its `language` (`he`, `en`, `ru` or `ar`) when the person says what it's spoken in. Then call `wait_for` with `kind` `import` and its id until `done` is true. For a recording already in Reely, find it with `list_clips`.
2. **Price the analysis.** If `get_clip` shows `language_unconfirmed`, or the estimate answers `language-unconfirmed`, Reely didn't hear for sure which language the recording is spoken in: ask the person, suggesting `detected_language` when there is one, and send their answer as `language`. Call `estimate_clip_analysis` and tell the person the exact price as it is formatted. Wait for a yes, then call `analyze_clip` with that amount as `expected_amount_agorot` and the same `language`. If the price changed, nothing was charged: ask again.
3. **Choose moments.** Call `wait_for` with `kind` `clip` and its id until `done` is true (each call waits up to 45 seconds). Show the moments, strongest first: the title, the opening line, why it works and the length. Let them choose; `adjust_moment` moves a moment's start or end.
4. **Make the reels.** Call `create_clip_reels` with the chosen moment ids (free). Each becomes a studio video: carry on as `/reely:reel` does from step 2, pricing each reel and waiting for a yes before rendering it.

Mention the chapters it found: `youtube_chapters` is ready to paste into a YouTube description. A failed analysis costs nothing. If it was analyzed in the wrong language, price it again with `redo: true` and the right `language` (free once when Reely chose the language), and wait for a yes before `analyze_clip`: its moments, chapters and transcription are replaced, and reels already made from it stay.
