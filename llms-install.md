# Installing sandbox.co MCP Server

Hosted remote MCP server using Streamable HTTP. No local installation or build step is required.

## Public Read-Only Catalog (No Sign-In)
1. Add remote MCP server URL: `https://mcp.sandbox.co/public`
2. Transport: `streamable-http`
3. No authentication required (5 read-only catalog search, inspect, and compare tools).

## Workspace MCP (OAuth 2.1)
1. Add remote MCP server URL: `https://mcp.sandbox.co/mcp`
2. Transport: `streamable-http`
3. Complete OAuth 2.1 sign-in in the browser window opened by your MCP client.

## Gemini CLI
`gemini extensions install https://github.com/Sandbox-VC-Studio/sandbox-mcp`

Documentation: https://sandbox.co/connect-ai
