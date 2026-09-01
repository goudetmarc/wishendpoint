# RFC: WishEndpoint v0.4 — The Supply Side: Programmatic Sellers

**Author:** Marc Goudet (RINA)
**Status:** Draft
**Version:** 0.4-draft
**Date:** September 1, 2026
**Extends:** v0.2 (pull primitive), v0.3 (negotiation, push, deposit rail)
**Resolves:** v0.3 open question 5 (cluster-level offers)
**License:** Apache 2.0

---

## Abstract

v0.2 and v0.3 made demand fully agentic: an assistant can publish an engaged
wish, hold a deposit under a mandate with zero human gestures, negotiate a
counter, and hear about offers by push. Supply, meanwhile, still responds by
hand — a human seller in a web terminal.

v0.4 completes the market's symmetry. It gives sellers a programmatic
surface: account-bound API keys, a PII-safe read view of engaged demand
(individual wishes and aggregated clusters), programmatic offers with the
operator's compliance guards, cluster-level responses, and push events for
the seller's side of a negotiation. With v0.4, both halves of a transaction
can be agents — and the human gestures that remain (the buyer's acceptance,
the seller's pricing policy) are the ones each side chose to keep.

## 1. Motivation

Three facts from the reference implementation drove this draft:

1. **Demand is already agentic end-to-end.** On 2026-09-01 a wish was
   created, deposited (mandate, off-session), countered and monitored
   entirely by an assistant. The only manual step left in the market is the
   seller's response.
2. **The cluster is the seller's natural unit.** Transitive semantic
   grouping turned 104 redundant pairs into 21 demand clusters, the largest
   holding 9 buyers for one product. "N committed buyers want X" is an
   order-book line, and answering it one wish at a time is busywork begging
   for automation.
3. **Engaged demand is safe to expose.** Every production wish is backed by
   a reservation (v0.3 §4), which makes a programmatic demand feed
   spam-resistant by construction — the same property that protects the
   operator protects the seller reading the feed.

## 2. Seller identity

- Sellers authenticate with operator-issued keys, `rina-seller-*` prefixed,
  SHA-256 stored, revocable — **bound to a verified seller account** (unlike
  buyer agent keys, which are platform-scoped: an offer, a cap check and an
  eventual payout all need a seller identity).
- Scopes: `market:read`, `offer:write`. A key carries both by default;
  read-only keys are valid.
- Issuance is operator-side (back-office) in v0.4; self-service issuance is
  an open question (§8).

## 3. The demand surface (read)

### 3.1 Individual wishes

`GET /v1/market/wishes?category=&max_budget=&condition=&page=`

Returns active, deposit-secured, non-test wishes. **PII rules of v0.2 §6
apply strictly**: buyer pseudonym only, no names, no avatars, no history.
Each row carries what a pricing decision needs: category, brand, model,
condition, budget ceiling, deposit amount and status, negotiation mode and
remaining rounds, expiry, provenance (`source: agent | ui`).

### 3.2 Demand clusters

`GET /v1/market/decks?category=&min_volume=`

The aggregated view: wish count, total committed volume, budget range,
average budget, category, similarity class (deterministic or semantic),
formation date. Clusters reference their wish ids so a seller can drill into
§3.1 rows.

### 3.3 Rate limits

Per-key sliding window, tiered like v0.2 §7; cluster reads are cheap and
limited generously, wish list reads follow the standard tier.

## 4. Programmatic offers (write)

`POST /v1/market/offers` — `{ wish_id, price, message?, delivery_days? }`

Operator guards, all normative:

- The wish must be active, non-test, and open to offers.
- `price > 0`; comparative price framing rules (v0.2 §5.2) apply to
  `message`.
- **One pending offer per wish per seller** — a second POST replaces
  nothing and returns `409 OFFER_EXISTS`; withdraw first.
- **Concentration cap** (v0.2 §5.3): the operator MUST refuse offers that
  would push the seller past its category share cap
  (`409 CONCENTRATION_CAP`).

`DELETE /v1/market/offers/{id}` — withdraw a pending offer. Feeds the
buyer's `offer.withdrawn` push event (v0.3 §3).

Acceptance stays exactly where v0.2 put it: with the buyer. A programmatic
offer can be countered by the buyer's agent (v0.3 §2) and re-offered by the
seller's — the negotiation state machine is unchanged, only the hands are.

## 5. Cluster-level offers (resolves v0.3 OQ5)

`POST /v1/market/decks/{id}/offers` — `{ price, message?, delivery_days? }`

Semantics chosen for v0.4: **fan-out, no coupling**. The operator creates
one individual offer per wish in the cluster, at the same price, each
subject to §4's guards individually (a wish already carrying this seller's
pending offer is skipped, the cap is evaluated against the whole batch).
Each buyer sees a normal offer and accepts or ignores independently.

Deliberately excluded from v0.4: minimum-quantity conditioning ("I sell
only if ≥5 accept"). Conditional fills turn the marketplace into an auction
with coupled outcomes and consent questions this draft does not want to
rush; it stays an open question (§8.1).

The response reports the fan-out honestly: `{ created: n, skipped: m,
reasons: [...] }` — no silent truncation.

## 6. Seller push

Registration is **per key** (not per wish): `{ webhook_url, events }` set at
issuance or via `PATCH /v1/market/notify`. Events:

- `offer.countered` — the buyer's agent countered (price, round budget).
- `offer.accepted` — the buyer accepted; payment window open.
- `offer.rejected` — terminal for that offer.
- `deck.matched` — a new cluster formed in a category the key watches
  (optional subscription; the "wake up, there is demand" signal). RINA's
  implementation derives "watched categories" from the seller's own activity:
  offers submitted over the last 90 days. The scan is hourly with an
  overlapping window; `event_id` is deterministic
  (`deck-matched-<deck_id>-<seller_id>`) so redeliveries collapse at an
  idempotent receiver.

Delivery semantics are identical to v0.3 §3: signed body
(`X-Wish-Signature`), at-least-once, 3 attempts with backoff, polling is the
source of truth, SSRF rules on the URL.

## 7. Compliance carried over

Nothing in v0.4 relaxes v0.2's rules. Buyer PII stays pseudonymized until
acceptance. The concentration cap moves from advisory (UI could bypass
nothing anyway) to normative at the API boundary. Comparative framing stays
banned in seller messages. Test-tier wishes never appear in the feed.

## 8. Open questions

1. **Conditional cluster fills** (min-quantity) — auction semantics,
   deferred.
2. **Self-service key issuance** — KYC/verification flow before a seller
   can mint keys without the operator.
3. **Seller reputation in the feed** — should wish rows show the count of
   competing offers (yes today) and their price range (§4 tension with
   §5.2)?
4. **`deck.matched` granularity** — category-level watch vs embedding-based
   inventory matching (the seller uploads a catalog, the operator matches
   semantically).

## 9. Implementation status (RINA)

| Piece | Status |
|---|---|
| Seller keys (`seller_api_keys`, account-bound) | Live (2026-09-01) |
| Demand surface §3 (wishes + decks) | Live (2026-09-01) — verified E2E, PII-safe |
| Programmatic offers §4 | Live (2026-09-01) — M2M loop verified E2E |
| Cluster offers §5 | Live (2026-09-01) — uncoupled fan-out with honest reporting |
| Seller push §6 | Live (2026-09-01) — offer.countered/accepted/rejected (incl. batch losers) + deck.matched (hourly scan, category-activity watch, deterministic event ids) |
| Concentration cap guard | Normative at the boundary (single + cluster paths) |
| Buyer-side effects (offer.received on programmatic offers) | Free — §4 rides the same insert path |

---

*Feedback: same channels as v0.2/v0.3.*
