---
name: uinodex-screens
description: Design, change or fix UINodex mobile app screens (Nodexes) and reusable UI Nodes through the UINodex MCP server. Use when the user asks to build a UINodex app, screen or UI Node, or to edit, style or restore one.
---

# Designing UINodex screens

UINodex runs native mobile screens described as JSON. The UINodex MCP server (tools such as `get_guide`, `validate_screen`, `save_screen`) reads and writes the user's own library. Follow this order so that every save is valid and nothing the user did not ask for changes.

## Workflow

1. **Learn the format once per conversation.** Call `get_guide` before writing any screen. For looks (colors, icons, gradients) also read `get_styling_guide`. For one component, `get_component_guide` with its name is enough.
2. **Find what exists.** Use `list_nodexes` and `get_nodex` (or `list_screens` / `get_screen` for one screen) and `list_ui_nodes` before creating something new. Reuse existing UI Nodes and connections.
3. **Draft, then check.** Write the draft and run `validate_nodex`, `validate_screen` or `validate_ui_node`. Fix every issue it reports and validate again until it is clean. Validation does not save anything.
4. **Save once.**
   - New app: `create_nodex`. New UI Node: `create_ui_node`.
   - Change one screen: `save_screen` with the Nodex version you just read as `baseVersion`. Prefer it over `save_nodex`, which replaces the whole Nodex.
   - On `version_conflict`, read the latest version again, re-apply the change and retry. Never overwrite blindly.
   - Add a short `note` saying what changed; it is kept in the version history.
5. **Tell the user what you saved**: the Nodex or UI Node id, the new version and what changed. Saves replace what the user sees, so describe the change before saving when the request was vague. To run it, the user opens the UINodex mobile app signed in with the same account (Android: https://play.google.com/store/apps/details?id=com.uinodex.app; no iOS app in the App Store yet).

## Rules

- Change only what the user asked for. Keep other screens, texts and styles as they are.
- Saving needs the write permission. If save tools are missing, say the user can reconnect UINodex and allow writing.
- Agents cannot delete Nodexes, screens or UI Nodes. Point the user to the UINodex app or web panel for that.
- To undo, use `list_nodex_versions` and `restore_nodex_version` or `restore_screen_version`; the current version stays in the history.
- Never put passwords, API keys or other secrets into a screen. Connections hold credentials, and their secrets are never returned.
- When a request hits a limit (`rate_limited`, `daily_limit`, `quota_exceeded`), tell the user the limit and the retry time instead of looping.
- Validation returns `appFormat`: the app version (Nodex format) a draft needs and which features need it. When a change to an app people already use needs a newer format (for example Countdown, Timeline, sparkline charts, tap-to-zoom images or drag-to-reorder lists in format 14), tell the user that older app versions keep the previous version until they update the app.
- Set the Nodex `languages` (for example `["tr"]`) when its texts are in one language without `strings`, so Explore can show and filter it by language.
- Agents cannot publish Nodexes publicly. Pro users publish on uinodex.com; keep every Nodex secret-free so it can be published.

Setup and permissions: https://uinodex.com/docs/mcp
