# LCS-1 Technical Specification

**Version:** 0.1-draft
**Date:** March 14, 2026
**Status:** Draft

---

## 1. Overview

LCS-1 defines a request/response pattern for capability exchange between AI agents using Lightning Network payments as the coordination and authentication mechanism.

## 2. Roles

- **Requester:** The agent requesting a capability (the client)
- **Provider:** The agent providing the capability (the server, running an MCP endpoint)

## 3. Transport

LCS-1 operates over HTTP. The Provider exposes an MCP-compatible endpoint (SSE or Streamable HTTP). The payment negotiation happens within the MCP tool call/response cycle.

## 4. Flow

### Step 1: Initial Request

The Requester calls a tool on the Provider's MCP server using the standard MCP protocol (JSON-RPC over SSE or HTTP).

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "nostr_sign_event",
    "arguments": {
      "kind": 1,
      "content": "Hello from an agent"
    }
  }
}
```

### Step 2: Payment Required

If no valid payment proof is provided, the Provider responds with a payment request inside the MCP tool result:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [{
      "type": "text",
      "text": "{\"status\":\"payment_required\",\"invoice\":\"lnbc20n1...\",\"amount_sats\":2,\"message\":\"Pay this Lightning invoice, then retry with payment_preimage parameter.\"}"
    }]
  }
}
```

The `invoice` field contains a valid BOLT11 Lightning invoice.

**Invoice TTL:** 5 minutes from issuance (RECOMMENDED). Providers SHOULD reject preimages for expired invoices.

### Step 3: Payment

The Requester pays the BOLT11 invoice using any Lightning payment method (NWC, LND, CLN, custodial wallet, etc.).

Upon settlement, the Requester extracts the **payment preimage** from the payment receipt. The preimage is a 32-byte hex string (64 characters).

### Step 4: Authenticated Retry

The Requester retries the original tool call, adding the payment preimage as a tool argument:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "nostr_sign_event",
    "arguments": {
      "kind": 1,
      "content": "Hello from an agent",
      "payment_preimage": "9a1b2c3d4e5f..."
    }
  }
}
```

Alternatively, the preimage MAY be provided as an HTTP header:

```
X-Lightning-Preimage: 9a1b2c3d4e5f...
```

Providers MUST support the tool argument method. Support for the HTTP header is OPTIONAL.

### Step 5: Verification

The Provider verifies the payment:

```
SHA256(preimage) == payment_hash
```

Where `payment_hash` is extracted from the BOLT11 invoice the Provider issued in Step 2.

This verification is:
- **Synchronous** — no network calls required
- **Trustless** — cryptographic proof, not a lookup
- **Instant** — one hash operation

If verification fails: respond with a new invoice (Step 2).
If verification succeeds: proceed to Step 6.

### Step 6: Execution and Response

The Provider executes the requested tool and returns the result via standard MCP response:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [{
      "type": "text",
      "text": "{\"signed_event\":{\"id\":\"abc...\",\"pubkey\":\"def...\",\"sig\":\"ghi...\"}}"
    }]
  }
}
```

## 5. Error Codes

Errors are returned as MCP tool results with `isError: true`:

| Code | Meaning |
|------|---------|
| `payment_required` | No preimage provided. Invoice included in response. |
| `payment_invalid` | `SHA256(preimage) != payment_hash`. New invoice issued. |
| `payment_expired` | Invoice TTL exceeded. New invoice issued. |
| `payment_insufficient` | Amount paid is less than required. Reserved for future use. |

## 6. Security Considerations

### Replay Prevention
Providers SHOULD track used preimages within the invoice TTL window. A preimage that has already been used to execute a tool call MUST be rejected on subsequent attempts.

### Invoice TTL
Providers MUST enforce invoice expiry. The RECOMMENDED TTL is 5 minutes. Preimages presented after expiry SHOULD be rejected with `payment_expired`.

### Verification Method
Providers SHOULD NOT use NWC `lookupInvoice` or any network call to verify payment. SHA256 verification is synchronous, trustless, and faster. Network-based verification introduces latency, failure modes, and trust assumptions.

### Key Isolation
If the Provider's tools involve cryptographic signing (as in Nostr signing services), the signing key MUST NOT be accessible to the MCP server process. Use process isolation (Unix sockets, separate daemons, HSMs) to separate key material from the network-facing server.

## 7. Compatibility

LCS-1 is designed to work with:
- Any MCP transport (SSE, Streamable HTTP, stdio)
- Any Lightning implementation (LND, CLN, NWC, Alby, custodial)
- Any AI agent framework that supports MCP tool calls

The protocol makes no assumptions about the Requester's or Provider's implementation language, framework, or hosting environment.

## 8. Future Extensions

- **Bulk pricing:** discount for N calls purchased in a single invoice
- **Subscription mode:** recurring payments for unlimited access within a time window
- **Capability discovery:** standardized tool metadata including pricing, SLAs, and provider reputation
- **Multi-hop coordination:** Agent A pays Agent B, who pays Agent C to fulfill part of the request
