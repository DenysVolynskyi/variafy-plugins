# Variafy plugin

[Variafy](https://www.variafy.com) connects AI assistants to Meta (Facebook and Instagram) ad accounts, CRM payments and
account alerts through MCP. Meta ad changes (pauses, budgets, new campaigns and ads) come back as a preview with the effect on
spend first and are applied only after you confirm them; one switch stops all changes, and the last change can be undone for 14
days. Payments and lead stages from your CRM (Pipedrive, HubSpot, Salesforce and others), a Google Sheet or an uploaded file are
matched to the ads that brought them, and connected Meta accounts are checked for account, delivery and spend problems. Meta
approved the Variafy app in App Review in November 2026.

This repository packages the Variafy connector as a plugin for Claude Code, Codex, Cursor and Gemini CLI.

The plugin brings two things:

- **The Variafy connector** (`https://www.variafy.com/mcp`). You sign in with your Variafy account the first time it is used.
- **The `variafy-ads` skill**: how to work with Variafy, and seven Meta ads workflows — morning check, wasted spend, why cost per
  result rose, launching a campaign, refreshing creatives, a client report and a tracking check.

## Access

Variafy is in a free beta and access is by invitation for now: join the waiting list at
[variafy.com/waitlist](https://www.variafy.com/waitlist). Variafy is independent and not affiliated with Meta.

## Claude Code

```
/plugin marketplace add DenysVolynskyi/variafy-plugins
/plugin install variafy@variafy
```

Then run `/mcp`, choose **variafy** and sign in.

## Codex

```
codex plugin marketplace add DenysVolynskyi/variafy-plugins
```

Then type `/plugins`, open **Variafy** and choose **Install plugin**. Codex asks you to sign in to Variafy.

## Cursor

Sign-in uses OAuth, so the plugin needs no token. To add only the connector, put the address in `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "variafy": { "url": "https://www.variafy.com/mcp" } } }
```

Then connect **variafy** in Cursor's MCP settings and sign in with your Variafy account in the browser.

If OAuth sign-in is not available, issue a token in the Variafy console under **Assistant connection** and send it as a header
instead:

```json
{ "mcpServers": { "variafy": { "url": "https://www.variafy.com/mcp", "headers": { "Authorization": "Bearer sk_live_YOUR_TOKEN" } } } }
```

## Cline and other MCP clients

Variafy is a remote MCP server; there is nothing to install or build. Add it to your client's MCP settings
(for Cline: `cline_mcp_settings.json`) with the token from the Variafy console under **Assistant connection**:

```json
{ "mcpServers": { "variafy": { "url": "https://www.variafy.com/mcp", "headers": { "Authorization": "Bearer sk_live_YOUR_TOKEN" } } } }
```

Clients that support OAuth can use the URL alone and sign in when asked. See [llms-install.md](llms-install.md) for agent setup steps.

## Gemini CLI

```
gemini extensions install https://github.com/DenysVolynskyi/variafy-plugins
```

Then run `/mcp auth variafy` and sign in. The extension adds the connector and the `variafy-ads` skill with the same
seven workflows.

## Other assistants

Claude, ChatGPT, Claude Code, Cursor, Grok and Mistral Vibe connect to the same address. Gemini custom apps are available
only to some accounts and regions, and we have not tested that connection ourselves. Steps for each:
[variafy.com/help](https://www.variafy.com/help#connect-assistant).

## Check that it works

Ask the assistant: "Call start_here and show my ad accounts." It answers with the connected ad accounts and your plan.

## Links

- [Help](https://www.variafy.com/help) · [Privacy](https://www.variafy.com/privacy) · [Terms](https://www.variafy.com/terms)
- Support: support@variafy.com

The connector is listed in the official MCP Registry as `com.variafy/variafy`.
