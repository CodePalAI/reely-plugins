---
name: captions
description: Get the captions of a finished Reely reel as an SRT file. Use when the person asks for the subtitles or the captions file of a reel they made in Reely, or writes כתוביות, קובץ כתוביות, SRT.
---

Captions for: $ARGUMENTS

1. **Find the reel.** If they gave a render id, use it. Otherwise call `list_videos`, pick the video they mean (ask when it isn't clear), and call `get_video` for its renders, newest first; take the newest one whose status is `done`.
2. **Get the captions.** Call `get_captions` with the render id. They run on the reel's own clock, after its cuts, so they match the reel rather than the original recording.
3. **Hand them over.** Where you can write files, save them as `<video name>.srt` in UTF-8 and say where. Otherwise show them in a code block.

Captions are free. If the reel isn't done yet, say so and offer to check again in a minute.
