# Installing the Variafy MCP server (for AI agents)

Variafy is a hosted, remote MCP server. Do not clone, build or run anything locally.

1. Server URL: `https://www.variafy.com/mcp` (transport: Streamable HTTP).
2. Authentication:
   - If the client supports MCP OAuth, add the URL only; the user signs in to Variafy in the browser when the client asks.
     The server supports dynamic client registration (`https://www.variafy.com/.well-known/oauth-authorization-server`).
   - Otherwise ask the user for a token from the Variafy console (**Assistant connection**, starts with `sk_live_`) and send it as
     the header `Authorization: Bearer <token>`.
3. Example configuration.

   Cursor (`~/.cursor/mcp.json`), sign-in with OAuth:

```json
{ "mcpServers": { "variafy": { "url": "https://www.variafy.com/mcp" } } }
```

   Cline (`cline_mcp_settings.json`), or any client without OAuth:

```json
{ "mcpServers": { "variafy": { "url": "https://www.variafy.com/mcp", "headers": { "Authorization": "Bearer sk_live_YOUR_TOKEN" } } } }
```

4. Check the connection by calling the `start_here` tool. It returns the connected ad accounts and the workspace plan.

Notes for the agent: never ask the user for their Facebook password; the user connects ad accounts in the Variafy console with
Facebook sign-in. Every ad change returns a preview first and runs only after the user confirms it. Variafy is a free beta with
access by invitation (https://www.variafy.com/waitlist).
