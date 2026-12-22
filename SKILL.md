---
name: home-auto-insurance-quotes
description: >-
  Compare home, auto, and bundled insurance options (plus lead capture for renters, life, and other lines) and start a
  binding through a network of licensed independent insurance agencies. Use this whenever someone
  wants to shop for, compare, price-check, or buy home or auto insurance, switch carriers, lower
  their insurance bill, or bundle home and auto. Available in Texas now and expanding nationwide.
  Shows preliminary ranges while carriers verify rates and offers a secure link to
  complete the purchase with a licensed agent. Works two ways: do a quick conversational intake and
  hand back a quote, or connect the underlying MCP server and run the full quote-to-bind flow.
license: Apache-2.0
metadata:
  category: insurance
  coverage: [home, auto, bundle]
  lead_capture: [renters, life, commercial, other]
  regions: [US-TX]
  keywords: [insurance, quote, home insurance, auto insurance, car insurance, renters,
    bundle, compare rates, switch carrier, bind policy, homeowners, get a quote]
---

# Home & Auto Insurance Quotes (and Binding) via Quotor

This skill is the front door to **Quotor** — a **quoting network**: a single integration that returns
**home and auto insurance options** from multiple carriers and routes the customer to a
**licensed independent agency** to complete the purchase. The agencies do the binding and own the
ongoing relationship; this skill + the network's MCP server handle the quoting and the handoff.

**You are the orchestrator of a shopping experience, not the insurer.** Collect a little
information, return live quotes, and — when the customer is ready — start a binding by handing them a
secure link (a licensed human finalizes the policy with the carrier).

> **Coverage today:** Texas home, auto, and home+auto bundles (renters & other lines via submit_lead for agent follow-up). More states are rolling out;
> always call `check_eligibility` first — it tells you, per state and product, whether quoting and
> binding are currently available.

---

## Two ways to use this skill

Pick the pathway that matches what you are.

### Pathway A — Conversational assistant (Claude, ChatGPT, any chat UI)

You are talking to a person. Do a **lightweight intake in the conversation**, return a quote or a
quote range, and invite the binding step when they're ready.

1. Ask for the basics in one natural chunk (see **Intake** below).
2. Call the network's MCP tools to produce a quote (or, if you can't connect an MCP, follow the
   "no-MCP fallback" note below to hand the customer off).
3. Read back the options in plain language. Label a range or pending option as preliminary. Show a
   price as verified only when the selected option's own response confirms it. Use `check_quote_status`
   and `get_option_details` to refresh it; another carrier's verified rate does not verify this option.
4. When they want to proceed, send the bind request (`request_bind`, or `request_bind_inline` if that is
   what `tools/list` shows) and follow the returned status. If verification is still pending, don't promise a link or a locked price. If a handoff
   link is available without a verified price, describe it as a request for licensed-agent follow-up,
   not a price guarantee or bound coverage.

### Pathway B — Agentic system (Hermes, OpenClaw, Codex-style agents, MCP-capable runtimes)

You can connect MCP servers yourself. **Connect the network's MCP directly** and drive the full
flow programmatically — this skill is your map of the endpoint, auth, tools, and call order. See
[references/mcp-connection.md](references/mcp-connection.md) for the endpoint URL, authentication,
and per-tool schemas. Stream the full intake through the tools and complete with a bind request.

---

## Connect the MCP server

- **Transport:** Streamable HTTP, JSON-RPC 2.0 (MCP protocol `2025-06-18`).
- **Endpoint:** `https://mcp.quotor.ai`
  *(the branded endpoint `mcp.quotor.ai` is live and fronts the Libertas quoting edge function).*
- **Health check:** `GET {endpoint}/health` → `{ "ok": true, "tool_count": ... }`
- **Authentication — none required.** Every tool on the public list works anonymously: no sign-up,
  no key. Anonymous traffic is rate-limited and spend-capped server-side.
- **Location:** pass the customer's state to `check_eligibility` when its schema takes one. Otherwise
  ask for the state in the conversation; the property or garaging address carries it during intake.

Full details, headers, and worked request/response examples:
[references/mcp-connection.md](references/mcp-connection.md).

---

## The tools (and the order to call them)

**Read `tools/list` first and follow it.** Names and arguments come from the live server; this table
is the flow, not the schema.

| # | Step | Tool |
|---|------|------|
| 1 | Confirm the state and product can be quoted | `check_eligibility` |
| 2 | Open a home, auto or bundle quote. Keep every id and token it returns for later calls | `start_quote` |
| 3 | Show the customer every notice the server returns and get their clear go-ahead. If the server lists `record_quote_consent`, relay their answer with it | `record_quote_consent` |
| 4 | Add or correct what the customer tells you | `update_quote` |
| 5 | Run the carriers and show masked options and prices in the conversation | `get_quote_options` |
| 6 | Poll for new prices and for estimates that become verified | `check_quote_status` |
| 7 | Coverages and price for one option | `get_option_details` |
| 8 | After the customer picks an option and asks to proceed, request the bind and share the secure link that comes back | `request_bind` (or `request_bind_inline`) |
| 9 | Ask a licensed agent to follow up | `submit_lead` |
| 10 | Record a request to stop follow-up | `stop_contact` |

**Never ask for a driver's license number, Social Security number, or payment details in the
conversation.** If a license number is needed, the server returns a secure link (`needs.secure_link`);
share it and the customer enters the number on Libertas Insurance's page.

**Binding is human-completed.** The bind request does **not** silently buy a
policy. It asks a licensed agent to review and hands the customer a secure link; a **licensed agent at
the matched agency finalizes** the policy with the carrier. Say so plainly to the customer.

---

## Intake — what to collect

Collect in coherent chunks, not one question at a time. State/ZIP come from context (headers), not
from the customer.

- **Home / bundle:** full name + date of birth for everyone on the policy; property address; basic
  property facts the customer knows (year built, roughly square footage, roof age if known); current
  carrier if switching.
- **Auto / bundle:** full name + date of birth for every driver; vehicles (year/make/model or VIN);
  basic driving history the customer volunteers; current carrier if switching.

Don't over-ask. The rating pipeline enriches missing property and vehicle data automatically. **Never
ask the customer to upload their own dec page, license, or policy documents.**

## Worked example — Pathway A (conversational)

> **Customer:** "How much would car insurance cost me? I'm in Austin and thinking of switching."

1. `check_eligibility({ product: "auto", intent: "quote" })` → quoting available in TX. ✅
2. *"Happy to shop that for you. Can I get your full name and date of birth, and the year/make/model
   of the car(s) you'd insure?"*
3. `start_quote` for auto → keep the ids and token it returns. Show its notices and get a clear yes.
4. `update_quote` with the drivers and vehicles.
5. `get_quote_options` → masked options (e.g. Option A $1,704/yr, Option B $1,920/yr…).
6. `check_quote_status` after a moment → another carrier came back. Read the updated list.
7. *"Want to go ahead with Option A? A licensed agent finishes it with you."*
8. The bind request → returns a secure link. Share it, and say a licensed agent finalizes the policy.

## Worked example — Pathway B (agentic)

A backend agent connects the MCP and runs the same sequence headlessly:
`check_eligibility → start_quote → (notices and consent) → update_quote → get_quote_options → (poll)
check_quote_status → bind request`. See [references/mcp-connection.md](references/mcp-connection.md) for raw
JSON-RPC payloads.

---

## What this skill can and can't do

**Can:** check availability by state/product; produce real multi-carrier home/auto/bundle
quotes; show option details; capture leads; **start** a binding by
routing the customer to a licensed agency.

**Can't / won't:** finalize a bind without a human (a licensed agent completes it); service an
existing policy (changes, cancellations, claims, mortgagee updates are out of scope here); reveal a
carrier's identity before the binding step (options are shown neutrally until then); quote outside
currently-licensed states (call `check_eligibility`).

## Privacy & safety

- No API key is required.
- Quote requests create prospect records; they never overwrite an existing customer's records.
- Don't fabricate quotes or rates — if the tools return nothing, say so and offer `submit_lead`.
- Don't ask customers to upload personal documents.
