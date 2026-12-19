# UINodex agent plugins

Plugin packages that connect AI agents to UINodex, which builds native mobile app screens from declarative JSON.

| Folder | For | Manifest |
| --- | --- | --- |
| `claude/uinodex` | Claude Code and the Claude directory | `.claude-plugin/plugin.json` (MCP server declared inline) |
| `codex/uinodex` | ChatGPT and Codex plugin directory | `plugin.json`, `mcp.json` |
| [antigravity/uinodex](antigravity/uinodex) | Google Antigravity | `plugin.json`, `mcp_config.json` |
| `.claude-plugin/marketplace.json` | Claude Code marketplace for this repository | lists `claude/uinodex` |

All three plugins point at the same remote MCP server, `https://mcp.uinodex.com/mcp`, and carry the same `uinodex-screens` skill. Keep the `SKILL.md` files identical.

Install in Claude Code:

```
/plugin marketplace add devburak/uinodex-plugins
/plugin install uinodex@uinodex
```

Install in Google Antigravity:

```sh
agy plugin install https://github.com/devburak/uinodex-plugins/tree/main/antigravity/uinodex
```

Then open **Plugins > Installed > UINodex** and enter your UINodex personal API key.

Setup guide: https://uinodex.com/docs/mcp
