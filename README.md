# sandbox.co MCP Server

sandbox.co is a marketplace of growth plays and operator playbooks. Your AI can find a play for your goal, inspect its steps, apps, and workspace files, draft or edit playbooks, and credit the operator who wrote it. Approval and payment always happen inside sandbox.co. Sign in with your sandbox.co account over OAuth 2.1.

## Remote Endpoint

- **Server URL:** `https://mcp.sandbox.co/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.1 (PKCE S256, Dynamic Client Registration, and Client ID Metadata Documents)
- **Setup Guide:** https://sandbox.co/connect-ai
- **Server Card:** `https://mcp.sandbox.co/.well-known/mcp/server-card.json`

## Quick Setup

### Claude / ChatGPT / Cursor / Windsurf / Codex

Add a remote Streamable HTTP MCP server pointing to:

```json
{
  "mcpServers": {
    "sandbox": {
      "url": "https://mcp.sandbox.co/mcp"
    }
  }
}
```

When prompted, sign in with your sandbox.co account via OAuth.

## Example Prompts

- "Search available growth plays and tools in my sandbox.co workspace."
- "Inspect my active growth playbook draft and summarize the next step."
- "List the files in my sandbox.co workspace and read the strategy brief."

## Legal & Support

- **Website:** https://sandbox.co
- **Documentation:** https://sandbox.co/connect-ai
- **Privacy Policy:** https://sandbox.co/privacy
- **Terms of Service:** https://sandbox.co/terms
- **Support:** hello@sandbox.co
