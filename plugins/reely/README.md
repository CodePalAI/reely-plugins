# Reely for Claude

Reely turns a video in Hebrew, English, Russian or Arabic into a vertical reel with captions and an opening title. This plugin connects Claude Code to your own Reely account and adds six shortcuts.

## What it adds

| Shortcut | What it does |
| --- | --- |
| `/reely:reel` | A video file or link becomes a reel. The price is shown in shekels, and nothing renders until you say yes. |
| `/reely:captions` | A finished reel's captions, saved as an `.srt` file. |
| `/reely:clips` | A long recording in Hebrew, English, Russian or Arabic (a lecture, podcast or webinar) becomes its strongest moments, and the moments you choose become reels. |
| `/reely:edit` | Change a reel in the studio before rendering it: captions, title, music, voice-over, B-roll, trims and saved styles. |
| `/reely:publish` | Post or schedule a finished reel or carousel to Instagram, TikTok, Facebook or YouTube, and see how posts did. |
| `/reely:price` | Your balance, the price list in shekels, and a link to top up. |

You can also just ask: "תעשה ריל מהסרטון הזה", "make a reel from ~/Movies/talk.mp4". The skills and Reely's own tool descriptions guide Claude through uploading, pricing and rendering.

## Install

In Claude Code:

```
/plugin marketplace add CodePalAI/reely-plugins
/plugin install reely@reely
```

Then run `/mcp`, choose `plugin:reely:reely`, sign in with your Reely account and approve access. There is nothing to paste: sign-in is OAuth, and you can disconnect at any time from Reely's connections page.

From a shell or a setup script:

```
claude plugin marketplace add CodePalAI/reely-plugins
claude plugin install reely@reely
```

## Updates

Third-party marketplaces don't update automatically unless you turn it on. Update with `claude plugin update reely@reely`, or turn on auto-update for the `reely` marketplace in `/plugin` → Marketplaces.

## Other places

- **Claude on the web or desktop:** add Reely as a custom connector with the address `https://app.reely.co.il/mcp`. The step-by-step guide for each assistant is on Reely's connections page.
- **No person to sign in** (a script, CI or a scheduled job): create an API key at `https://app.reely.co.il/developers/keys` and call the API, or add the server with the key in a header. Replace `YOUR_REELY_KEY` with the key, which starts with `rly_live_`:

  ```
  claude mcp add --transport http reely https://app.reely.co.il/mcp --header "Authorization: Bearer YOUR_REELY_KEY"
  ```

  Keep keys out of this plugin's files and out of anything you commit.

Documentation: https://app.reely.co.il/developers/docs/mcp

## Privacy

The plugin holds no data and no secrets. It points Claude at Reely's server, and you sign in to your own account. What Reely stores and why: https://reely.co.il/privacy. Terms: https://reely.co.il/terms.

Support: support@reely.co.il
