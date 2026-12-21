# UINodex agent plugins

Plugin packages that connect AI agents to UINodex, which builds native mobile app screens from declarative JSON.

![UINodex demo: turn your API or MCP server into a native mobile app — no WebView, no LLM at runtime](assets/demo.gif)

| Folder | For | Manifest |
| --- | --- | --- |
| `claude/uinodex` | Claude Code and the Claude directory | `.claude-plugin/plugin.json` (MCP server declared inline) |
| `codex/uinodex` | ChatGPT and Codex plugin directory | `plugin.json`, `mcp.json` |
| `antigravity/uinodex` | Google Antigravity | `plugin.json`, `mcp_config.json` |
| `.claude-plugin/marketplace.json` | Claude Code marketplace for this repository | lists `claude/uinodex` |

All three plugins point at the same remote MCP server, `https://mcp.uinodex.com/mcp`, and carry the same `uinodex-screens` skill. Keep all `SKILL.md` files identical.

Install in Claude Code:

```
/plugin marketplace add devburak/uinodex-plugins
/plugin install uinodex@uinodex
```

Codex and ChatGPT: open `/plugins` in Codex (or chatgpt.com/plugins) and search for UINodex, or add the server by hand:

```
codex mcp add uinodex --url https://mcp.uinodex.com/mcp
codex mcp login uinodex
```

Google Antigravity: install directly from this repository, then open **Plugins > Installed > UINodex** to enter your personal `UINODEX_API_KEY` from https://uinodex.com/panel/keys and enable the plugin:

```
agy plugin install https://github.com/devburak/uinodex-plugins/tree/main/antigravity/uinodex
```

Cursor, VS Code & other MCP clients: connect directly to `https://mcp.uinodex.com/mcp` using Streamable HTTP with OAuth 2.1 or a personal Bearer API key. Copy-paste JSON configs are available at https://uinodex.com/docs/mcp#other

What the agent builds runs in the UINodex mobile app and can be previewed live in your browser:

- Live browser previews (no signup needed): https://uinodex.com/explore
- Android app (Google Play): https://play.google.com/store/apps/details?id=com.uinodex.app (iOS is not in the App Store yet; web panel previews work everywhere)
- Setup guide: https://uinodex.com/docs/mcp · Español: https://uinodex.com/es/docs/mcp
