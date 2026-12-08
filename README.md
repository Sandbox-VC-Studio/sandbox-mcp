# sandbox.co MCP Server

sandbox.co is the marketplace of growth plays: step-by-step go-to-market playbooks written by real operators alongside a verified catalog of GTM tools with vendor-sourced pricing and live connection options.

## Remote Endpoints

- **Public Catalog (no sign-in, read-only):** `https://mcp.sandbox.co/public` (Streamable HTTP, 5 read-only tools: `sandbox_public_play_search`, `sandbox_public_play_get`, `sandbox_public_app_search`, `sandbox_public_app_get`, `sandbox_public_app_compare`)
- **Workspace MCP (OAuth 2.1 / scoped API keys):** `https://mcp.sandbox.co/mcp` (PKCE S256, Dynamic Client Registration, Client ID Metadata Documents; OAuth MCP never pays or approves payments)
- **Setup Guide:** https://sandbox.co/connect-ai
- **Developer Docs:** https://sandbox.co/mcp
- **Server Card:** `https://mcp.sandbox.co/.well-known/mcp/server-card.json`
- **Glama Connector:** https://glama.ai/mcp/connectors/co.sandbox/mcp

## Quick Setup

### Gemini CLI Extension (Public Catalog)

```bash
gemini extensions install https://github.com/Sandbox-VC-Studio/sandbox-mcp
```

### Claude / ChatGPT / Cursor / Windsurf / Codex

For read-only catalog browsing without sign-in:

```json
{
  "mcpServers": {
    "sandbox": {
      "url": "https://mcp.sandbox.co/public"
    }
  }
}
```

For full workspace access (OAuth 2.1 sign-in):

```json
{
  "mcpServers": {
    "sandbox": {
      "url": "https://mcp.sandbox.co/mcp"
    }
  }
}
```

## Example Prompts

- "Compare HubSpot and Attio using sandbox.co, including sourced pricing, free plan details, and live connection options."
- "Find published LinkedIn growth plays on sandbox.co and walk me through the top featured play."
- "Search my sandbox.co workspace playbooks and list active tasks."

## Legal & Support

- **Website:** https://sandbox.co
- **Documentation:** https://sandbox.co/connect-ai
- **Privacy Policy:** https://sandbox.co/privacy
- **Terms of Service:** https://sandbox.co/terms
- **Support:** hello@sandbox.co
