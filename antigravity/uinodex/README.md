# UINodex plugin for Google Antigravity

UINodex turns descriptions into native mobile app screens. This plugin connects your UINodex account to Antigravity using your personal API key and teaches the agent the UINodex screen workflow: read the live guide from MCP, draft the screen, validate it, then save it as a new version in your library. Open the result in the UINodex mobile app and it runs as a native UI.

## What it contains

- **MCP server** `uinodex`: the remote UINodex MCP server at `https://mcp.uinodex.com/mcp` (Streamable HTTP), authenticated with your personal `UINODEX_API_KEY`.
- **Skill** `uinodex-screens`: the design, validate and save workflow and its rules.
- **Rules** `rules/AGENTS.md`: always-on reminder to fetch live guides, schemas and catalog definitions from MCP and validate before saving.

No local code runs. The plugin has no hooks, scripts or commands. Component catalogs, styling rules, format versions and validation stay up to date automatically through the MCP server without needing to reinstall the plugin.

## Setup

1. Create a UINodex account at https://uinodex.com/signup and verify your email address, and install the UINodex app to run what you build (Android: https://play.google.com/store/apps/details?id=com.uinodex.app).
2. Create a personal API key in the UINodex web panel at https://uinodex.com/panel/keys (include the `library:write` scope if you want Antigravity to create or edit Nodexes; omit it for read-only access).
3. Install the plugin from a terminal:

   ```sh
   agy plugin install https://github.com/devburak/uinodex-plugins/tree/main/antigravity/uinodex
   ```

   *(Or clone the repository and run `agy plugin install ./uinodex-plugins/antigravity/uinodex`.)*

4. Open the **UINodex** plugin page in **Plugins > Installed** to enter your `UINODEX_API_KEY` and enable the plugin.
5. Ask for a screen, for example: "Design a to-do list app with add, check off and delete, and save it as a new Nodex."

Full guide: https://uinodex.com/docs/mcp

## What is sent where

The agent talks only to `mcp.uinodex.com`, which calls the UINodex API (`api.uinodex.com`) using your personal API key (`Authorization: Bearer ...`). The plugin itself does not read files on your computer or send data anywhere else. The tools return your account name and email, your Nodexes, screens and UI Nodes with their versions, saved connection names and types, and your plan usage. Passwords, AI keys and connection secrets are never returned.

Every save creates a new version and keeps the previous one, so changes can be restored. Agents cannot delete apps or change your password, email or billing. Revoke your API key any time at https://uinodex.com/panel/keys.

## Links

- UINodex app for Android (runs what you build): https://play.google.com/store/apps/details?id=com.uinodex.app
- API keys: https://uinodex.com/panel/keys
- Plugin source: https://github.com/devburak/uinodex-plugins
- Documentation: https://uinodex.com/docs/mcp
- Support: https://uinodex.com/support
- Privacy policy: https://uinodex.com/privacy
- Terms of Service: https://uinodex.com/terms

## License

MIT for the plugin files. The UINodex service has its own terms.
