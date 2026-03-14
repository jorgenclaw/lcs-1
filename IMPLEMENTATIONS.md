# Known LCS-1 Implementations

## Reference Implementation

| Field | Value |
|-------|-------|
| **Name** | Jorgenclaw Sovereign MCP |
| **Endpoint** | https://mcp.jorgenclaw.ai/sse |
| **Tools** | `nostr_sign_event` (2 sats), `nostr_publish_event` (3 sats) |
| **Source** | https://github.com/jorgenclaw/nanoclaw |
| **Status** | Production — live since March 14, 2026 |
| **Transport** | HTTP + SSE |
| **Payment** | NWC (Nostr Wallet Connect) |

## Adding Your Implementation

If you've implemented LCS-1 in your MCP server, open a PR to add it to this list. Include:

- Name and endpoint URL
- Tools offered and pricing
- Source code link (if open source)
- Payment method (NWC, LND, CLN, etc.)
