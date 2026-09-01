# RFC: WishEndpoint v0.3 — Negotiation, Push, and the Engaged-Demand Rail

**Author:** Marc Goudet (RINA)
**Status:** Draft
**Version:** 0.3-draft
**Date:** September 1, 2026
**Supersedes:** v0.2 sections 4 (protocol flow) and 10 (open questions 3, 4, 5)
**Target protocol:** ACP (`rfc.extensions.md`, spec/2026-01-30)
**License:** Apache 2.0

---

## Abstract

v0.2 defined the pull primitive: a buyer's agent publishes a structured,
deposit-backed purchase intent, and sellers respond with competing offers.
Between April and September 2026 the reference implementation went end-to-end
in production — agent-created wishes, OAuth-connected assistants, card
pre-authorizations, seller offers relayed back through MCP tools — and that
exercise answered three of v0.2's open questions and exposed two gaps.

v0.3 folds those answers into the protocol:

1. **Counter-offer at the protocol level** (answers open question 4).
2. **Push notifications to agents** — polling was the gap the first live
   round-trip made obvious.
3. **The deposit rail, specified** (answers open questions 3 and 5):
   reservation-only semantics, hand-off and mandate flows, deposit as spam
   deterrent.
4. **Agent identity**: two first-class rails — operator-issued agent keys, and
   user-delegated OAuth 2.1 ("Connect") with standard discovery.
5. **Demand aggregation signals** sellers can act on.

Nothing in v0.2's wish/offer schemas changes shape; v0.3 is additive.

---

## 1. Changes from v0.2

| Area | v0.2 | v0.3 |
|---|---|---|
| Counter-offer | Out of scope ("operator-specific") | Protocol-level, bounded rounds |
| Agent notification | Polling `GET /wishes/{id}/offers` | Webhook events + polling fallback |
| Deposit | Abstract "deposit token" | Reservation-only rail, two acquisition flows |
| Identity | API keys (`rina-test-*` / `rina-prod-*`) | Keys **or** Connect (OAuth 2.1 PKCE) |
| Discovery | — | RFC 9728 (resource) + RFC 8414 (auth server) |
| Aggregation | — | Operator MAY expose demand clusters to sellers |

---

## 2. Counter-offer

v0.2's flow stopped at offer → accept/reject. Real negotiation needs a bounded
counter round, and it must stay inside the wish's declared negotiation mode.

`POST /v1/offers/{id}/respond` gains `action: "counter"`:

```json
{ "action": "counter", "counter_price": 265, "message": "optional, ≤ 500 chars" }
```

Rules:

- Only valid while the offer is `pending` and the wish's `negotiation.mode`
  is `open` or `limited_iterations` with rounds remaining.
  `take_it_or_leave_it` wishes MUST reject with `409 negotiation_closed`.
- `counter_price` MUST be ≤ the wish's `price.max_unit_price`. Comparative
  price framing rules (v0.2 §5.2) apply to `message`.
- A counter puts the offer in state `countered`; the seller may re-offer
  (which decrements the round budget) or withdraw. Round accounting is
  per-offer, capped by `negotiation.max_rounds`.
- Acceptance of a re-offer remains a human gesture: the endpoint returns a
  buyer confirmation URL, never an autonomous close (v0.2 §5.1 unchanged).

State machine per offer:

```
pending ──accept──▶ confirmation_required ──(human)──▶ accepted
   │ ╲──reject──▶ rejected
   └──counter──▶ countered ──re-offer──▶ pending   (rounds-1)
                     └──withdraw──▶ withdrawn
```

## 3. Push notifications

The first production round-trip (2026-09-01) showed the asymmetry: sellers
learn about demand instantly, but the buyer's agent only learns about supply
when it polls. v0.3 adds an optional `notify` object at wish creation:

```json
"notify": { "webhook_url": "https://agent.example/hooks/rina", "events": ["offer.received"] }
```

- Events: `offer.received`, `offer.countered`, `offer.withdrawn`,
  `wish.expiring` (24h before), `deal.confirmed`.
- Delivery: `POST` with the event payload, signed
  `X-Wish-Signature: sha256=HMAC(body, agent_secret)` — the same secret
  family as the wish signature. At-least-once; receivers MUST be idempotent
  on `event_id`.
- Retries: 3 attempts with exponential backoff, then the operator drops the
  event; polling remains the fallback and the source of truth.
- Webhook URLs are agent-scoped, registered at wish creation or on the
  Connect grant — never taken from a third party.

## 4. The deposit rail (normative)

v0.2 mentioned a deposit token abstractly. v0.3 specifies its semantics while
staying payment-provider-agnostic (answers open question 3):

- A `deposit_token` represents a **reservation, never a charge**. The
  operator MUST verify, server-side, that the underlying instrument is a
  hold (reference implementation: a manual-capture PaymentIntent in state
  `requires_capture`) covering `price.deposit_amount` in the wish currency.
- No code path on the operator side may capture before offer acceptance;
  capture-at-accept belongs to the settlement layer, out of scope here.
- Two acquisition flows, transparent to the agent:
  - **Hand-off (B1):** `POST /v1/deposit/authorize` returns a short-lived
    confirmation URL; the buyer confirms the bank imprint in their own
    browser; the agent polls the hand-off status for the token.
  - **Mandate:** a capped, revocable off-session authorization established
    once under the buyer's session; subsequent deposits mint without a
    hand-off, falling back to B1 on SCA challenge.
- **Deposit as spam deterrent** (answers open question 5): production-tier
  wishes REQUIRE a deposit; the test tier (clearly flagged `test_mode`)
  does not, and operators MUST exclude test wishes from seller surfaces.
  This RFC takes the position that a reservation-backed wish is the spam
  filter — no CAPTCHA, no reputation prerequisite.

## 5. Agent identity and discovery

Two rails, equal citizens:

- **Agent keys** (v0.2): operator-issued, tiered (`test` / `production`),
  suitable for autonomous or platform agents.
- **Connect (new):** user-delegated OAuth 2.1 — code + PKCE S256 only,
  public clients, rotating refresh tokens, scopes `wish:create`,
  `wish:read`, `deposit:authorize`. Wishes created under a Connect token
  belong to the connected buyer.

Discovery is standard so any OAuth-capable MCP client can find the flow
unaided: the MCP surface serves RFC 9728 protected-resource metadata and
answers unauthenticated requests with `401 WWW-Authenticate
resource_metadata=…`; the authorization server publishes RFC 8414 metadata
at `/.well-known/oauth-authorization-server`. (Verified live against the
claude.ai connector, 2026-09-01.)

## 6. Demand aggregation signals

Operators MAY cluster compatible wishes (deterministic product match or
embedding similarity) and expose the cluster to sellers as a single
actionable object — volume, budget range, deposit total. This is an
operator-side surface, not a federated primitive; wish PII rules (v0.2 §6)
apply per underlying wish. Federation stays an open question.

## 7. Open questions (v0.3)

1. **Federation** — carried over from v0.2, still open.
2. **Offer binding period** — carried over, still open.
3. **Counter-offer by the agent, autonomously?** This draft allows an agent
   to *send* a counter (it commits nothing), while acceptance stays human.
   Should operators be allowed to require human confirmation on counters
   above a threshold?
4. **Webhook trust** — is HMAC over the body sufficient, or should push
   adopt an existing standard (HTTP Message Signatures)?
5. **Cluster-level offers** — should a seller be able to answer an
   aggregated cluster with one offer fanned out to N wishes, and what does
   buyer consent look like there?

## 8. Implementation status (RINA, 2026-09-01)

| Piece | Status |
|---|---|
| Wish create/read, deposit hand-off, HMAC wish signature | Live, verified E2E |
| Connect OAuth + RFC 9728/8414 discovery | Live, verified against claude.ai |
| MCP server (6 tools, stateless Streamable HTTP) | Live (`rina-mcp.crdnl.io`) |
| Offer relay to agent (poll) | Live, verified E2E |
| Counter-offer (§2) | Live (2026-09-01) — rides the chat rail, unit-tested mapping |
| Push notifications (§3) | Live (2026-09-01) — offer.received, deal.confirmed (on buyer acceptance) and wish.expiring (hourly scan, deduped) |
| Mandate flow | Implemented, not yet exercised E2E |
| Demand clusters (§6) | Live operator-side (semantic decks) |

---

*Feedback: same channels as v0.2.*
