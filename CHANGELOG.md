# Changelog

## 1.2.0

- Added a Grok plugin manifest (`.grok-plugin/plugin.json`) that uses the same MCP server and skill as the Cursor plugin.
- Made the skill and README wording apply to both Cursor and Grok.
- Documented the network endpoint and credentials the plugin uses.

## 1.1.0

- Switched the hosted server configuration from legacy SSE to Streamable HTTP at `https://mcp.wiv.ai/mcp`.
- Replaced placeholder API-key configuration with Cursor's browser-based Wiv OAuth flow.
- Expanded guidance for the current Wiv MCP capabilities and official Claude connector.

## 1.0.0 (initial release)

- Initial Cursor Marketplace plugin for WIV Workflow MCP.
- Remote (SSE) connection to hosted WIV MCP with URL and X-API-Key.
- Plugin manifest, README, and optional rules/skills for discovery.
