# UINodex Rules

When designing, editing, validating, or restoring UINodex apps (Nodexes), screens, or reusable UI Nodes:

- Always load live guidance, component schemas, and styling rules from the `uinodex` MCP server (`get_guide`, `get_styling_guide`, `get_component_guide`, `get_catalog`, `get_nodex_schema`) instead of relying on memorized component names or formats.
- Always run `validate_nodex`, `validate_screen`, or `validate_ui_node` until validation passes before saving.
- Always read the latest version first and pass `baseVersion` when saving changes to existing Nodexes, screens, or UI Nodes.
- Never place passwords, API keys, or other secrets inside a Nodex screen or UI Node.
