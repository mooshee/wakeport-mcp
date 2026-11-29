# Wakeport MCP

Event and notification gateway MCP server for connected mailboxes, delivery records, and notification subscriptions.

[Website](https://wakeport.io) · [Privacy Policy](https://wakeport.io/privacy) · [Terms of Service](https://wakeport.io/terms) · [Support](https://wakeport.io/support) · [Moosh Works](https://mooshworks.com)

## Quick start

1. Add `https://mcp.wakeport.io/mcp` in an MCP client that supports Streamable HTTP and OAuth 2.0 with PKCE (`S256`) and dynamic client registration.
2. Let your client discover OAuth endpoints from `https://mcp.wakeport.io/.well-known/oauth-protected-resource` and `https://mcp.wakeport.io/.well-known/oauth-authorization-server`.
3. Select the authorized account during consent and grant `mcp:read` (or `mcp:read mcp:write` when marking auth challenges used).
4. Call `get_capabilities` and `list_accounts` to confirm the connection is active and see which tools are enabled for your grant.

You can also install the skill directly:

```bash
npx skills add mooshee/wakeport-mcp
```

## OAuth discovery and scopes

| Metadata or endpoint | URL |
|---|---|
| Streamable HTTP MCP | `https://mcp.wakeport.io/mcp` |
| Protected resource metadata | `https://mcp.wakeport.io/.well-known/oauth-protected-resource` |
| Authorization server metadata | `https://mcp.wakeport.io/.well-known/oauth-authorization-server` |

- `mcp:read` grants eight read tools: `get_capabilities`, `list_accounts`, `get_status`, `list_deliveries`, `list_events`, `get_event`, `list_subscriptions`, and `list_auth_challenges`.
- `mcp:write` adds `mark_auth_challenge_used`.

Public OAuth connections return bounded metadata for one selected account. Responses exclude message bodies, email subjects, sender addresses, one-time codes, verification links, provider error text, and mailbox credentials.

## Client configs included

- Standard MCP: [`mcp.json`](mcp.json), [`.mcp.json`](.mcp.json)
- Official MCP Registry: [`server.json`](server.json) (`io.github.mooshee/wakeport`)
- Codex / OpenAI plugin: [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json), [`plugin.json`](plugin.json)
- Claude plugin & marketplace: [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json), [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)
- Cursor plugin: [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json), [`.cursor/mcp.json`](.cursor/mcp.json)
- Gemini CLI extension: [`gemini-extension.json`](gemini-extension.json)
- AWS Kiro Power: [`POWER.md`](POWER.md)
- Smithery & Glama: [`smithery.yaml`](smithery.yaml), [`glama.json`](glama.json)
- Skill: [`skills/wakeport-agent-inbox/SKILL.md`](skills/wakeport-agent-inbox/SKILL.md)

## Support

- Website: [https://wakeport.io](https://wakeport.io)
- Email: `support@wakeport.io`
- Phone: `(423) 497-0505` (`+14234970505`)

## Version

Package version `1.0.0`. See [CHANGELOG.md](CHANGELOG.md).

## License

Public manifests, documentation, and skills in this repository use the [MIT License](LICENSE). The Wakeport service and private source code are not included in this repository.

---

Built by [Moosh Works](https://mooshworks.com) ([https://mooshworks.com](https://mooshworks.com)).
