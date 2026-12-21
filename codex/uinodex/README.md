# UINodex plugin for ChatGPT and Codex

UINodex turns descriptions into native mobile app screens. This plugin connects your UINodex account to the agent and teaches it the UINodex screen workflow: read the guide, draft the screen, validate it, then save it as a new version in your library. Open the result in the UINodex mobile app and it runs as a native UI.

## What it contains

- **MCP server** `uinodex`: the remote UINodex MCP server at `https://mcp.uinodex.com/mcp` (Streamable HTTP). It is run by IKONX, the provider of UINodex.
- **Skill** `uinodex-screens`: the design, validate and save workflow and its rules.

No local code runs. The plugin has no hooks, scripts or commands.

## Setup

1. Create a UINodex account at https://uinodex.com/signup and verify your email address, and install the UINodex app to run what you build (Android: https://play.google.com/store/apps/details?id=com.uinodex.app).
2. Install the plugin from the ChatGPT and Codex plugin directory, or in Codex CLI run `codex mcp add uinodex --url https://mcp.uinodex.com/mcp` and `codex mcp login uinodex`. The first time the agent uses a UINodex tool, sign in to UINodex in your browser and choose the permissions: read only, or read and write.
3. Ask for a screen, for example: "Design a to-do list app with add, check off and delete, and save it as a new Nodex."

Full guide: https://uinodex.com/docs/mcp

## What is sent where

The agent talks only to `mcp.uinodex.com`, which calls the UINodex API (`api.uinodex.com`) for your account. Sign-in uses OAuth 2.1 with PKCE at `uinodex.com`. The plugin itself does not read files on your computer or send data anywhere else. The tools return your account name and email, your Nodexes, screens and UI Nodes with their versions, saved connection names and types, and your plan usage. Passwords, AI keys and connection secrets are never returned.

Every save creates a new version and keeps the previous one, so changes can be restored. Agents cannot delete apps or change your password, email or billing. Remove access any time under API keys in the UINodex web panel.

## Links

- UINodex app for Android (runs what you build): https://play.google.com/store/apps/details?id=com.uinodex.app
- Plugin source: https://github.com/devburak/uinodex-plugins
- Documentation: https://uinodex.com/docs/mcp
- Support: https://uinodex.com/support
- Privacy policy: https://uinodex.com/privacy
- Terms of Service: https://uinodex.com/terms

## License

MIT for the plugin files. The UINodex service has its own terms.
