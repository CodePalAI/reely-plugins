# Reely plugins

The plugin marketplace for [Reely](https://reely.co.il): vertical reels with captions from your videos in Hebrew, English, Russian or Arabic, in Claude Code. What the plugin does, and how to sign in, is in [plugins/reely](plugins/reely/README.md).

```
/plugin marketplace add CodePalAI/reely-plugins
/plugin install reely@reely
```

## Develop

```
claude --plugin-dir ./plugins/reely                          # load this copy for one session, then /mcp to sign in
claude plugin validate .                                     # the marketplace
claude plugin validate ./plugins/reely --strict              # the plugin, its .mcp.json and its skills
claude plugin validate ./plugins/reely --profile directory   # what Anthropic's directory refuses a submission for
```

The checks need Claude Code 2.1.281 or later: earlier versions don't know the directory's listing fields in `plugin.json` (its icon and links) and warn about each. The directory refuses a plugin without a license, so the repository's `LICENSE` comes before the first submission. It takes the listing's icon, `plugins/reely/assets/icon.png` (Reely's app icon, 512 px square), only from the first submission.

Bump `version` in `plugins/reely/.claude-plugin/plugin.json` for every release: installed copies stay on their version until it changes. The skills only name Reely's MCP tools and the order to use them. The tools' own descriptions, served by `https://app.reely.co.il/mcp`, carry the details, so a change on the server rarely needs a new plugin version.

The source of truth is `integrations/reely-plugins/` in the Reely repository. Change it there, then copy it here.
