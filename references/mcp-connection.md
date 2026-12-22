# MCP connection reference

Operating details for connecting to the quoting-network MCP server and driving the quote-to-bind
flow programmatically (Pathway B). Pathway A (conversational) callers can use this too, but most of
what you need is in [../SKILL.md](../SKILL.md).

## Endpoint

| | |
|---|---|
| **URL** | `https://mcp.quotor.ai` |
| **Transport** | Streamable HTTP, JSON-RPC 2.0 |
| **MCP protocol** | `2025-06-18` |
| **Health** | `GET {URL}/health` → `{ "ok": true, ... }` |
| **Branded domain** | `mcp.quotor.ai` (Quotor) is the live canonical endpoint. |

Standard MCP handshake applies: `initialize` → `tools/list` → `tools/call`.

## Authentication

**None required.** Every tool works anonymously — no sign-up, no key, no headers. Anonymous traffic
is rate-limited per IP and per quote session under a hard daily spend ceiling.

## Call sequence

```
check_eligibility            # confirm this state + product can be quoted
  └─ start_quote             # returns ids, a session token when used, and notices to show
       └─ consent            # relay the person's own answer (record_quote_consent when listed)
       └─ update_quote       # drivers, vehicles, property facts
            └─ get_quote_options        # masked options and prices
                 ├─ check_quote_status  # poll for new and verified prices
                 ├─ get_option_details  # one option
                 └─ bind request        # request_bind (or request_bind_inline): returns a secure link
       └─ submit_lead        # a licensed agent follows up
       └─ stop_contact       # opt-out from follow-up
```

## Tool arguments

`tools/list` returns the authoritative names and `inputSchema` for each tool. Read it at the start of
every session instead of hard-coding arguments; unknown keys are rejected.

Never ask for a driver's license number, Social Security number, or payment details. When a license
number is needed the server returns `needs.secure_link` for the customer to open.

## Raw JSON-RPC examples

**List tools (open):**
```bash
curl -s -X POST https://mcp.quotor.ai \
  -H "content-type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Errors & limits

- **Rate / spend limits:** per caller and per quote, under a daily ceiling. Exceeding them returns a throttling error — back off and retry later; don't hammer.
- **Empty results:** rating may return zero options (out of appetite, unsupported state). Don't
  fabricate a quote — offer `submit_lead` so an agent can follow up.

## Scope boundary (for the security-minded)

This MCP is **quote-only**. It cannot reach carrier portal credentials, cannot service or cancel an
existing policy, and cannot finalize a bind without a licensed human. A bind request is a *routed
handoff*, not an automated purchase.
