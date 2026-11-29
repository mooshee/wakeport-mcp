---
name: wakeport
displayName: Wakeport
version: 1.0.0
author: Daniel Hallman
description: Event and notification gateway MCP server for connected mailboxes and alerts.
keywords:
  - mcp
  - email
  - notifications
  - wake-signals
  - oauth
mcpServers:
  wakeport:
    type: streamable-http
    url: https://mcp.wakeport.io/mcp
---

# Wakeport Power (AWS Kiro)

Author: Daniel Hallman ([Moosh Works](https://mooshworks.com))

Connect an authorized [Wakeport](https://wakeport.io) account over Streamable HTTP MCP to inspect account status, notification events, delivery records, subscriptions, and pending auth challenges. Built by [Moosh Works](https://mooshworks.com). Support: `(423) 497-0505` or `support@wakeport.io`.

## Quick start

1. Visit [Wakeport](https://wakeport.io) and add `https://mcp.wakeport.io/mcp` as a Streamable HTTP MCP server in Kiro.
2. Complete OAuth authorization via `https://mcp.wakeport.io/.well-known/oauth-protected-resource` with PKCE S256 and select your authorized account.

## MCP Server Configuration

```json
{
  "mcpServers": {
    "wakeport": {
      "type": "streamable-http",
      "url": "https://mcp.wakeport.io/mcp"
    }
  }
}
```

## Tools Available

With `mcp:read` (default):

- `get_capabilities`
- `list_accounts`
- `get_status`
- `list_deliveries`
- `list_events`
- `get_event`
- `list_subscriptions`
- `list_auth_challenges`

With `mcp:write` (optional):

- `mark_auth_challenge_used`
