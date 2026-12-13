# RFC: WishEndpoint — A Buyer-Pull Extension for Agentic Commerce

**Author:** Marc Goudet
**Status:** Draft — consolidated
**Version:** 0.6.1-draft
**Date:** December 13, 2026
**Supersedes:** v0.2 (April 19, 2026), v0.3 (September 1, 2026), v0.4 (September 1, 2026), v0.5 (September 4, 2026)
**Extension identifier:** `wish_endpoint/0.6`
**Target protocol:** ACP (`rfc.extensions.md`, spec/2026-01-30); compatible with UCP
**License:** text under CC BY 4.0; code samples and schemas under Apache 2.0 (see "License" at the end)

---

## Document history

| Version | Date | Author | Contribution |
|---|---|---|---|
| 0.2 | 2026-04-19 | Marc Goudet | The pull primitive: a structured, deposit-backed purchase intent ("wish") to which sellers respond with competing offers. Compliance and privacy primitives. |
| 0.3 | 2026-09-01 | Marc Goudet | Counter-offers, push events, the deposit rail (reservation-only, hand-off and mandate), agent identity (keys and OAuth 2.1 "Connect"), demand clusters. |
| 0.4 | 2026-09-01 | Marc Goudet | The supply side: programmatic sellers, demand surface, opportunities, cluster offers, cross-wish bundles, completeness gate, seller push. |
| 0.5 | 2026-09-04 | Marc Goudet | The wish as a multi-dimensional contract (price, conditions, patience, substitutability, engagement), the mandate-backed deposit, the price oracle. |
| 0.6 | 2026-12-13 | Marc Goudet | Consolidation of 0.2–0.5 into one document. Adds the **declared wish** tier (public, uncollateralized) and buyer-side demand discovery (wall search, joining). Makes the ACP checkout hand-off optional. |
| 0.6.1 | 2026-12-13 | Marc Goudet | Editor's notes resolved: the aggregate-demand display rule is confirmed (§14.2); publishing a matching note is a MUST again, and the reference implementation publishes one (§14.4); the horizon presets are confirmed (Annex C). |

This document replaces the four drafts above. Where it differs from them, this document is normative.

---

## Conventions

The key words MUST, MUST NOT, REQUIRED, SHOULD, SHOULD NOT, MAY and OPTIONAL are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in capitals.

Paths are relative to an operator's API base (for example `/v1/wishes`). Amounts are decimal numbers in the wish's currency.

---

## Abstract

The Agentic Commerce Protocol (ACP) and the Universal Commerce Protocol (UCP) define how AI agents buy from sellers. Both are seller-push: a seller exposes a checkout surface, an agent initiates a checkout, the transaction completes.

WishEndpoint inverts the direction of the handshake. A buyer, directly or through an agent, publishes a structured purchase intent — a **wish**: the product, the buyer's own price, a time horizon and the buyer's conditions. Other buyers who want the same thing can join it. Sellers respond with competing offers. The buyer chooses; acceptance is always a human gesture.

A wish exists in two tiers:

- a **declared wish** is public and carries no money: it is a signal of demand, signed with a pseudonym;
- an **engaged wish** is backed by a deposit — a reservation on the buyer's payment method, never a charge — and is what sellers can act on.

The passage from one tier to the other is the buyer's **engagement**. A deposit collateralizes exactly one wish at a time.

WishEndpoint does not replace ACP checkout. It adds the phase ACP does not address: the exchange of intent and offers before any checkout is initiated.

---

## 1. Motivation

### 1.1 What seller-push handles well, and what it does not

Seller-push protocols assume that the seller has listed inventory, that the buyer discovers it, and that the transaction is a function of price, availability and fit. For commodity commerce this works.

Three classes of transactions do not fit:

- **Scarcity-driven markets.** Rare sneakers, vintage watches, collector items. The buyer knows exactly what they want; listed inventory is thin or absent; price discovery is opaque and set unilaterally by the seller.
- **Conditional purchases.** Requirements that no catalog filter expresses: ethical sourcing, provenance, authenticity, repairability, condition.
- **Latent and aggregated demand.** A buyer willing to pay a given price for an item cannot signal it without committing to an existing listing, and buyers who share the same latent demand have no way to be seen together.

Each requires the buyer to **publish intent first**, and the seller to respond.

### 1.2 Four buyers a point-shaped intent mishandles

A wish is not a point (product, price). Four real buyers show why:

- **The moral buyer** wants the product at roughly market price but with hard requirements (origin, labor, materials). Price is not their adjustment variable — conformity is.
- **The patient buyer** wants the product at a rare price and will wait months. This is a **patient limit order**: it should match against events (clearances, end of line, a seller in a hurry), not the live flow.
- **The flexible buyer** would accept an equivalent product, but must be asked before anything else is suggested to them.
- **The collective buyer** joins others who want the same thing and asks the right question: *what happens to my deposit?*

When a protocol does not record a dimension, the market fills it in with a default the buyer never chose. This document records all of them (§5).

### 1.3 Why a declared tier

A deposit is a strong signal, and the right filter before a seller spends effort. It is also a barrier: most people who want something are not ready to reserve money on the first day. Requiring a deposit for any publication hides most real demand.

The declared tier lets demand exist in public first — as a priced, signed, consented statement — and lets the buyer engage later, when an offer is worth it. Spam resistance for this tier comes from membership, consent, pseudonymous signature and per-member caps, not from money (§4.1).

---

## 2. Relationship to the ACP ecosystem

### 2.1 ACP extension compliance

WishEndpoint is an ACP extension per `rfc.extensions.md` (spec/2026-01-30):

- advertised via `capabilities.extensions`, namespaced `wish_endpoint/0.6`;
- optional: sellers and agents opt in independently;
- negotiated through the `rfc.capability_negotiation.md` handshake.

A participant that does not advertise the extension is not visible to agents using it; the rest of ACP is unaffected.

### 2.2 UCP compatibility

The wish and offer schemas are transport-agnostic. A UCP-compatible operator can expose the same endpoints behind its own OAuth-protected surface.

### 2.3 Settlement

WishEndpoint ends at an accepted offer. How the deal is paid is **settlement**, out of this document's scope, with one requirement: settlement MUST honor the deposit semantics of §8.

Two settlement models are conforming:

- **Checkout hand-off (OPTIONAL).** The accepted offer carries a `checkout_handoff` block (§9.1) and the buyer's agent completes a standard ACP or UCP checkout on the seller's endpoint.
- **Operator-hosted settlement.** The operator settles the deal itself (payment window, capture, payout).

An operator MUST declare in its manifest (§14.5) which models it supports.

### 2.4 What this document is not

- Not a replacement for ACP checkout.
- Not a payment protocol: the deposit rail (§8) specifies reservation semantics and is provider-agnostic.
- Not a group-buying mechanism: buyers may join a wish (§7.2), but every buyer accepts every price individually (§14.1).

---

## 3. Roles and terms

- **Buyer** — a person who wants a product. Acts directly or through a **buyer agent** (an assistant acting with the buyer's delegated authority).
- **Member** — a buyer with an account at the operator. Writing a declared wish requires membership.
- **Operator** — the platform hosting a WishEndpoint: it stores wishes, enforces this document's rules, relays offers and events.
- **Seller** — a party that answers wishes with offers, by hand or through a **seller agent**.
- **Declared wish / engaged wish** — the two tiers (§4).
- **Deposit** — a reservation on the buyer's payment method; `held` (a live reservation) or `activable` (backed by a mandate, minted just in time) (§8).

---

## 4. The two tiers of a wish

### 4.1 Declared wish

A declared wish is a public statement: *this member wants this product, at this price, within this horizon.*

- It carries **no deposit** and no payment method.
- It is **public**: shown on the operator's public wall and readable without authentication (§7.1), signed with the author's **pseudonym** only.
- Its publication requires the author's **explicit consent to public display**, given in words the author has seen (§6.1).
- It MUST NOT be exposed on seller offer surfaces as actionable demand (§10.2), and sellers MUST NOT be able to make binding offers against it.
- Operators MUST protect this tier against spam without money. They MUST at least:
  - restrict writes to members (§13.3);
  - cap the number of open declared wishes per member;
  - keep a per-member rate limit.

  Operators MAY add further barriers (verified contact channel, invitation-only membership).

### 4.2 Engaged wish

An engaged wish is a declared or directly published wish backed by a deposit (§8).

- It is visible to sellers on the demand surface (§10.2) and may receive binding offers.
- It passes the completeness gate (§6.2) before any money is engaged.
- Its deposit is the single collateral of the contract (§8.5).

### 4.3 Engagement: from declared to engaged

A member MAY engage a declared wish at any time, by attaching a deposit — typically `activable`, backed by a mandate (§8.3) — of a chosen share of their own price.

- The engagement amount MUST be stated as an amount and as a share of the buyer's price.
- Operators MUST display an engaged wish as engaged (with its amount) to anyone who sees it, and MUST NOT display a declared wish as engaged.
- An engagement whose mandate is revoked, expired or out of cap MUST stop being displayed as engaged.

A buyer agent MAY also publish directly in the engaged tier (§6.2), skipping the declared stage.

### 4.4 Test tier

Orthogonal to the two tiers, a **test tier** exists for development:

- test wishes carry `test_mode: true`;
- they require no deposit;
- they MUST NOT appear on any seller surface or public wall shown to other users;
- they MUST be purged automatically. The reference implementation purges them after 24 hours.

---

## 5. The wish object

### 5.1 Shape

```json
{
  "wish": {
    "id": "wish_7f3a2b1c9d4e",
    "created_at": "2026-12-13T10:00:00Z",
    "expires_at": "2027-03-13T10:00:00Z",
    "tier": "declared | engaged",
    "agent": { "platform": "example-assistant", "version": "1.0" },
    "product_intent": {
      "category": "sneakers",
      "brand": "ExampleBrand",
      "model": "Runner 95",
      "variant": { "size_eu": 42 },
      "condition": "new | like_new | used | refurbished | any",
      "free_text": "Original release preferred",
      "substitution_policy": "strict | same_family | open"
    },
    "price": {
      "currency": "EUR",
      "max_unit_price": 180
    },
    "horizon": "now | flexible | standing",
    "conditions": [
      { "key": "authentic", "hard": true, "required_proof_level": 2 }
    ],
    "fulfillment": { "delivery_country": "FR", "max_delivery_days": 10 },
    "deposit": { "mode": "held | activable", "amount": 20, "percent": 11 },
    "engagement": { "mode": "solo | cohort | bundle", "ref": null },
    "negotiation": { "mode": "open | limited_iterations | take_it_or_leave_it", "max_rounds": 3 },
    "privacy": { "buyer_pseudonym": "buyer_9a7b", "pii_hidden_until_acceptance": true },
    "consent": { "version": "2026-11-22", "text": "…", "at": "2026-12-13T10:00:00Z" },
    "notify": { "webhook_url": "https://agent.example/hooks", "events": ["offer.received"] }
  },
  "capabilities": {
    "extensions": ["wish_endpoint/0.6"],
    "checkout_protocols": ["acp", "ucp"]
  }
}
```

**Required:**
- `id`, `created_at` and `expires_at`;
- `tier`;
- `product_intent.category`, or, for a declared wish, the buyer's own words in `free_text`;
- `price.currency` and `price.max_unit_price`;
- `capabilities.extensions`.

**Tier-specific:**
- A declared wish also requires `consent` and `privacy.buyer_pseudonym`.
- An engaged wish also requires `deposit`.

All other fields are optional. Platforms extend freely under `x_extensions`.

### 5.2 The five dimensions

Every wish has five coordinates, whether or not the buyer states them. Each new field defaults to the behavior an earlier agent would expect. An agent written for v0.4 therefore remains conforming.

| Dimension | Field | Default |
|---|---|---|
| Price | `price.max_unit_price` | — (required) |
| Conditions | `conditions[]` | none |
| Patience | `horizon` + `expires_at` | `flexible` |
| Substitutability | `product_intent.substitution_policy` | `same_family` |
| Engagement | `deposit`, `engagement` | declared tier: none; engaged tier: `held`, `solo` |

### 5.3 Price

The price is the buyer's own: the most they will pay per unit. It is the buyer's statement, not a target computed by the operator.

- Operators MUST NOT suggest a price derived from a store price, nor frame the buyer's price as savings against one (§14.2).
- Operators MAY read the price against a **market prior** (§7.3) to recommend a horizon or tell the buyer the price is rare.

### 5.4 Conditions

Each condition is `{ key, hard, required_proof_level }`.

- **One taxonomy.** An operator keeps a single registry of condition keys.
- **Hard conditions gate offers.** An offer that declines a hard condition MUST be rejected with `409 CONDITION_HARD_DECLINED`. A declined negotiable condition is carried on the offer for the buyer to weigh.
- **Variants are hard.** A declared variant (a size, a capacity) binds offers like a hard condition.
- **Proof levels** run from 0 to 5: 0 declaration, 1 brand statement, 2 invoice, 3 certificate, 4 third-party audit, 5 chain of custody. A seller may raise proof instead of lowering price.
- **Conditions travel.** They MUST be included on every seller read surface (§10.2), and SHOULD enter opportunity scoring (§10.3).

### 5.5 Patience: the horizon

- `now` — match against the live flow.
- `flexible` — the default.
- `standing` — a patient limit order. `expires_at` MAY extend to twelve months.

A standing wish:
- MUST NOT be presented with urgency signals;
- is excluded from the live feed;
- is queried explicitly by sellers (`?horizon=standing`), or met through event matching (clearances, end of line, launches).

Operators MAY offer the buyer presets instead of the enumeration. Annex C maps them.

### 5.6 Substitutability

- `strict` — this exact product. Substitute offers MUST be rejected with `409 SUBSTITUTION_NOT_ACCEPTED`.
- `same_family` — same brand or line, equivalent specification.
- `open` — anything that serves the underlying need.

Proactive product suggestions to the buyer are legitimate **only** for `open` wishes, because they were invited. Showing other buyers' wishes for a similar product is demand information, not substitution.

### 5.7 Engagement

`deposit` and `engagement` are specified in §8. A declared wish has neither.

---

## 6. Publication

### 6.1 Publishing a declared wish

`POST /v1/wall/wishes` (members only, §13.3)

```json
{ "words": "MacBook Pro 14 M5, 1 To", "price": 1480, "currency": "EUR",
  "horizon_days": 90, "category_id": null, "consent_confirmed": true }
```

- **Consent.** The operator publishes a consent sentence and its version. Without `consent_confirmed: true`, it MUST answer `400` with the sentence, and MUST NOT publish. A buyer agent MUST show that sentence to the buyer **word for word**, and set `consent_confirmed` only after a clear yes. The operator stores the version, the exact text and the time on the wish.
- **Pseudonym.** A member without a pseudonym cannot publish: `409 pseudo`. Pseudonyms are set by the member (`PUT /v1/wall/me`).
- **Publish first, identify after.** A declared wish is recorded at once, in the buyer's own words. The operator MAY then identify it: name the official product, its category, a reference image and price, and other wishes for the same product. Identification MUST NOT change the buyer's price, horizon or words, and MUST NOT block publication.
- **Caps.** Over the member's open-wish cap: `409 limit`. A missing required membership barrier (e.g. a verified channel, where the operator requires one): `403`.

Response: `201 { id, url }`.

### 6.2 Publishing an engaged wish: the completeness gate

`POST /v1/wishes` (agent key or Connect token, §13)

A deposit turns intent into engagement. Engaging money on "a shoe" is a trap for both sides. Before any money is engaged, the operator MUST therefore assess the wish:

- **`422 WISH_TOO_VAGUE`** when an attribute required by the category is missing, or when the described configuration is known not to exist. The response carries `clarifications[]` — a machine `field`, a human `question`, and `examples` — which the agent relays verbatim.
- On success, the operator returns a **`contract`**, which the buyer's visual contract page also shows. It holds:
  - the binding requirements offers will be judged against;
  - the price ceiling;
  - the deposit's true nature;
  - the negotiation terms.
- Coherence checks state only what the operator is sure of. An unknown combination is never flagged.

The gate applies **before money, not before publication**: a declared wish is never refused for vagueness (§6.1), but cannot become engaged until it passes the gate.

The deposit is supplied as `deposit_token` (a held reservation, §8.2) or by an active mandate with enough headroom (§8.3). Without either, a production-tier engaged publication fails with `DEPOSIT_REQUIRED`.

### 6.3 Clarification after publication

`PATCH /v1/wishes/{id}` MAY change **non-structural** fields only:
- `delivery_country`;
- appended `free_text`;
- `substitution_policy`;
- `horizon`.

Product and price are immutable on an engaged wish: changing them would invalidate the collateral and the offers made against it, so they require a new wish.

### 6.4 Publication errors

| Code | Status | Meaning |
|---|---|---|
| `MISSING_AUTH` / `INSUFFICIENT_SCOPE` | 401 / 403 | No credential, or a scope is missing |
| `members_only` | 403 | Declared-tier write with an agent key instead of a member's token |
| `consent` | 400 | Consent not confirmed; body carries the sentence to ask |
| `pseudo` | 409 | Member has no pseudonym yet |
| `limit` | 409 | Member's open-wish cap reached |
| `VALIDATION_ERROR` | 400 | Schema violation |
| `COMPARATIVE_PRICE_FRAMING` | 400 | The payload frames price as savings (§14.2) |
| `WISH_TOO_VAGUE` | 422 | Completeness gate (§6.2) |
| `DEPOSIT_REQUIRED` / `DEPOSIT_INVALID` | 402 | Engaged tier without a valid reservation or mandate |
| `RATE_LIMIT_EXCEEDED` | 429 | See §13.4 |

---

## 7. Demand discovery for buyers

### 7.1 Wall search

`GET /v1/wall/search?q=` — public, read-only, no credential.

It answers the question an agent should ask before publishing: *does anyone already want this, and at what price?* The response holds `exact` matches and `close` ones. For each open declared or engaged wish, it gives:
- the product and the buyer's price;
- the number of members who joined it, and the average of the prices they stated (§7.2);
- the comment count, the author's pseudonym, the expiry and a link.

No contact details, ever.

### 7.2 Joining a wish

`POST /v1/wall/wishes/{id}/join` (members only) — `{ "price": 1400 }` (optional).

A member who wants the same product joins the wish instead of duplicating it, optionally stating their own price. Calling it again leaves.

- Joining is a **demand signal**. It commits no money and creates no collective contract.
- Joining another wish never makes anyone accept anything on someone else's behalf. Each member who later engages does so on their own wish, at their own price (§14.1).
- The operator MAY show the number of joined members, and the range or average of their stated prices, under the display rule of §14.2.

### 7.3 The price oracle

`GET /v1/price-check?category&brand&model&target_price` — a free read, before any commitment (agent key or Connect token).

The first question a buyer agent asks is never "buy this"; it is "does this exist near this price?". The response has three parts:

1. **Feasibility.** The prior's fair range, with its resolution `level` and `source` — a category-level guess is never presented as a model fact. Also the **target percentile**: where the hoped-for price sits in the fair distribution.
2. **Outlook.** The category's close rate and median days-to-deal over recent finished wishes, with simulated rows excluded.
3. **Recommendation**, each carrying the exact next call:
   - `publish_now` — percentile ≥ 35: sellers can meet it today;
   - `raise_or_wait` — 12 to 35: ambitious;
   - `stand` — below 12: a standing wish with an `activable` deposit;
   - `no_benchmark` — a well-specified product in a category without price history: publish, with an honest "no reference price";
   - `refine` — no prior and an under-specified product: route through the completeness gate.

A privacy-preserving variant, where the agent learns *fits / does not fit* without revealing the target, is reserved for a later version.

---

## 8. The deposit rail

### 8.1 Reservation, never a charge

A deposit is a **reservation** on the buyer's payment method, covering an amount in the wish's currency.

- The operator MUST verify server-side that the instrument is a hold. In the reference implementation, that is a manual-capture payment authorization, never a charge.
- No path may capture before the buyer accepts an offer.
- A deposit is released when the wish expires or is withdrawn, or when the buyer declines every offer.
- A deposit MUST NOT be shared across buyers (`SHARED_DEPOSIT_REJECTED`).

### 8.2 Held deposit: the hand-off

`POST /v1/deposit/authorize` returns a short-lived confirmation URL. The buyer confirms the reservation in their own browser; the agent polls the hand-off for the resulting `deposit_token`.

The buyer's payment credentials never pass through the agent.

### 8.3 Activable deposit: the mandate

A card reservation lives about seven days; a wish may live a year. For long wishes, the reservation is not held — it is **minted just in time**:

- A **mandate** is established once under the buyer's session. It is a saved payment method with a per-wish cap, an aggregate cap and its own expiry, and is revocable at any time.
- An engaged wish backed by a mandate carries `deposit.mode: activable`.
- When the buyer accepts an offer, the operator mints the reservation off-session from the mandate. If that fails (for example on a strong-authentication challenge), acceptance answers `402 DEPOSIT_ACTIVATION_FAILED`, and the buyer falls back to the hand-off.

Sellers see `held` or `activable`. A valid mandate with enough headroom is a stronger signal than a held reservation about to lapse.

### 8.4 Reconciliation

An operator MUST periodically verify the state of every held reservation. A wish MUST NOT display a deposit as held once the underlying reservation has lapsed.

### 8.5 One deposit, one promise

A deposit collateralizes **exactly one execution path at a time**. The rules:

1. **The deposit never moves.** Joining a cohort or a bundle does not create, duplicate or transfer a reservation. The collective path reuses the wish's own deposit at settlement.
2. **No second hold.** Any flow that creates a second reservation for an already-collateralized wish violates this document.
3. **No status without money.** A deposit status may only be written by a flow that verified a live reservation or a valid mandate.
4. **One executable path.** While a wish is committed to a collective path (a cohort), the reference rule is hybrid:
   - while the cohort is short of its minimum size, the wish stays live solo, and the first path to conclude freezes the other;
   - once the cohort is viable, the wish is suspended from the solo feed.

   This rule was chosen by simulation, as it serves more buyers than pure suspension in most measured conditions.
5. **No duplicate commitments.** A buyer cannot hold two active engagements for the same resolved product.

---

## 9. Offers and negotiation

### 9.1 The WishOffer

```json
{
  "wish_offer": {
    "id": "offer_4b8c1d2e9f3a",
    "wish_id": "wish_7f3a2b1c9d4e",
    "seller": { "id": "seller_x", "pseudonym": "X_Vintage", "completed_deals": 340 },
    "price": { "currency": "EUR", "unit_price": 168 },
    "conditions": { "declined": [], "proof": { "authentic": 3 } },
    "substitute": false,
    "addons": [ { "label": "Extended warranty", "price": 29 } ],
    "validity": { "expires_at": "2026-12-14T10:00:00Z" },
    "checkout_handoff": {
      "protocol": "acp",
      "create_checkout_url": "https://seller.example/acp/checkout/create",
      "sku": "runner95_42"
    }
  }
}
```

- `addons` (at most 5) are shown beside the offer and are **never** included in the offered price.
- `checkout_handoff` is OPTIONAL (§2.3). When present, the buyer's agent completes the purchase through the named protocol after acceptance.

### 9.2 Counter-offers

`POST /v1/offers/{id}/respond` — `{ "action": "accept" | "reject" | "counter", "counter_price"?, "message"? }`

- A counter is valid only while the offer is `pending` and the wish's negotiation mode allows it. `take_it_or_leave_it` answers `409 negotiation_closed`.
- `counter_price` MUST NOT exceed the wish's `max_unit_price`. The rules of §14.2 apply to `message`.
- Rounds are counted per offer and capped by `negotiation.max_rounds`.

```
pending ──accept──▶ confirmation_required ──(human)──▶ accepted
   │ ╲──reject──▶ rejected
   └──counter──▶ countered ──re-offer──▶ pending   (rounds − 1)
                     └──withdraw──▶ withdrawn
```

### 9.3 Acceptance is human

An agent MAY send a counter, because it commits nothing. Acceptance MUST be a human gesture: the endpoint returns a buyer confirmation URL, never an autonomous close.

### 9.4 Failure modes

- **No offer before `expires_at`.** The wish expires and any deposit is released.
- **The buyer declines every offer.** The wish closes and any deposit is released.
- **An offer expires before acceptance.** It is withdrawn; the remaining offers stand.
- **Payment is not completed within the settlement window after acceptance.** The deal closes and the abandonment is recorded against the buyer's pseudonymous track record (§10.6).

---

## 10. The supply side

### 10.1 Seller identity

Sellers authenticate with operator-issued keys bound to a **verified seller account**. Keys are revocable, stored hashed, and carry the scopes `market:read` and `offer:write`.

### 10.2 The demand surface

- `GET /v1/market/wishes` returns **engaged**, non-test wishes only, with buyer PII rules applied strictly (§15). Each row carries:
  - category, brand, model and condition;
  - price ceiling;
  - deposit mode and amount;
  - conditions;
  - substitution policy;
  - horizon;
  - negotiation terms;
  - expiry;
  - provenance;
  - the buyer's pseudonymous track record.
- `GET /v1/market/decks` returns **clusters** of compatible engaged wishes (deterministic or semantic): volume, total deposit, price range, member wish ids.

Declared wishes are public demand (§7.1) but are not on this surface. A seller cannot make a binding offer against them.

### 10.3 Opportunities

`GET /v1/market/opportunities` tells a seller which demand it can win, and how. Each entry is typed, scored with an explainable score, and carries a `playbook` (the exact next call):

- `direct` — the seller's inventory matches and the price covers it.
- `negotiate` — inventory matches; the price gap is quantified.
- `substitute` — adjacent products, within the wish's substitution policy only.
- `bundle` — several wishes of the same buyer covered together.
- `bundle_sourcing` — one wish covered, more worth sourcing.

When the price is already fair and the wish has hard conditions, scoring SHOULD shift weight from price fit to conformity: *the price is fair — win on proof.*

### 10.4 Programmatic offers

- `POST /v1/market/offers` — `{ wish_id, price, message?, delivery_days?, addons? }`.
- `DELETE /v1/market/offers/{id}` withdraws an offer.

Guards (normative):
- the wish is engaged, active and not a test;
- one pending offer per wish per seller (`409 OFFER_EXISTS`);
- hard conditions and substitution policy are enforced (§5.4, §5.6);
- the concentration cap is enforced (§14.3, `409 CONCENTRATION_CAP`);
- the rules of §14.2 apply to `message`.

### 10.5 Cluster offers and bundles

- **Cluster offer** — `POST /v1/market/decks/{id}/offers`.
  - One offer at one price, fanned out as an independent offer to each wish in the cluster.
  - Each fanned-out offer passes the guards of §10.4.
  - No coupling between buyers: minimum-quantity fills are excluded.
  - The response reports `{ created, skipped, reasons }`.
- **Bundle offer** — `POST /v1/market/bundle-offers`.
  - Covers 2 to 10 wishes of **one** buyer.
  - `total_price` MAY be below the sum of the items, never above it.
  - Acceptance is atomic: all or nothing.
  - Declining leaves every wish unchanged.

### 10.6 Inventory matching

A seller MAY declare inventory (`POST/GET/DELETE /v1/market/inventory`). The operator embeds it in its wish space and ranks demand against it (`GET /v1/market/inventory/matches`).

---

## 11. Settlement

Settlement is out of scope (§2.3). This document constrains it only through:
- the deposit rail (§8): capture only after acceptance; release on failure;
- the human acceptance rule (§9.3);
- the PII rule (§15.4).

---

## 12. Events

### 12.1 Delivery

- Agents and sellers register an HTTPS `webhook_url`, which MUST be public (no IP literals, no localhost):
  - buyer agents per wish or per Connect grant;
  - sellers per key.
- Each event is a `POST`, signed `X-Wish-Signature: sha256=HMAC(body, secret)`.
- Delivery is at least once, with 3 attempts and exponential backoff. Receivers MUST be idempotent on `event_id`.
- Polling remains the source of truth.

### 12.2 Buyer events

| Event | When |
|---|---|
| `offer.received` | A seller made an offer |
| `offer.countered` | A seller re-offered after a counter |
| `offer.withdrawn` | A seller withdrew a pending offer |
| `wish.expiring` | 24 hours before `expires_at` |
| `deal.confirmed` | The buyer accepted an offer |
| `market.price_reached` | The operator's observed market price for the product dropped to the wish's price or below; fires once |

### 12.3 Seller events

| Event | When |
|---|---|
| `wish.matched` | A newly engaged wish this seller can serve (`match_basis`: inventory or category) |
| `deck.matched` | A new cluster formed in a category the seller watches |
| `offer.countered` / `offer.accepted` / `offer.rejected` | The buyer acted on the seller's offer |
| `deal.payment_expired` | The settlement window lapsed after acceptance |

---

## 13. Identity and authentication

### 13.1 Agent keys

Operator-issued keys, in two tiers: `test` and `production`. They are suitable for autonomous or platform agents. An agent key carries no member account.

### 13.2 Connect: user-delegated OAuth 2.1

- Authorization code flow with PKCE S256 only; public clients; rotating refresh tokens.
- Scopes: `wish:create`, `wish:read`, `deposit:authorize`.
- A wish created under a Connect token belongs to the connected buyer.
- **Discovery:**
  - the protected resource serves RFC 9728 metadata;
  - unauthenticated requests are answered with `401 WWW-Authenticate: Bearer resource_metadata="…"`;
  - the authorization server publishes RFC 8414 metadata at `/.well-known/oauth-authorization-server`.

Any OAuth-capable agent client can then find the flow unaided.

### 13.3 Members only for declared-tier writes

Writing on the public wall — publishing, joining, setting a pseudonym — requires a **Connect token**, which carries the member's own account. Agent keys MUST be refused with `403 members_only`.

Wall search (§7.1) requires no credential.

### 13.4 Rate limits

- Limits apply per credential, with read and write buckets kept separate: a free read MUST NOT consume write quota.
- Responses carry `X-RateLimit-Limit` and `X-RateLimit-Remaining`; a `429` adds `Retry-After`.

---

## 14. Compliance primitives

Operators MUST implement each primitive below, or declare an explicit waiver of it in their manifest (§14.5).

### 14.1 Individual consent

- Every buyer consents individually to the final price at the moment of acceptance. No delegated or representative acceptance on behalf of other buyers. (EU Directive 2011/83/EU; French Code de la consommation L.111-1.)
- Every member consents individually to the public display of their declared wish, with the exact sentence recorded (§6.1).

### 14.2 No collective price framing

Operators MUST NOT show a buyer a comparison of the form *"you would pay X alone, Y with others"*. Such framing can be read as incitement to concerted practice (Art. 101 TFEU; French Code de commerce L.420-1). Payloads and messages carrying such framing MUST be rejected (`COMPARATIVE_PRICE_FRAMING`).

Operators MAY display **aggregate demand information** about a wish: how many members joined it, and the range or average of the prices they stated. They may do so only:
- as a description of what buyers declared, never as a price obtained, offered or promised;
- never next to the individual buyer's price as a saving;
- never as a recommendation to change one's price.

### 14.3 Seller concentration cap

Operators SHOULD cap the share of fulfilled deals a single seller can capture in a category. The reference implementation caps a seller at 30 % over a rolling 90-day window, active above 10 deals per category per window.

The cap is enforced at the API boundary, on single and cluster offers alike.

### 14.4 Matching is not price optimization

- Matching and clustering SHOULD be semantic (product, variant, conditions), not optimized on lowest price: the price is a consequence of a match, not its target.
- Operators MUST publish a note describing the variables their matching, clustering and ranking use, and how each weighs. Anything a buyer is shown in price order MUST be disclosed in that note.

### 14.5 Manifest

Operators MUST serve a public manifest at `/.well-known/wish-endpoint`:

```json
{
  "extension": "wish_endpoint/0.6",
  "operator": "…",
  "jurisdiction": "FR",
  "tiers": ["declared", "engaged", "test"],
  "settlement": ["operator_hosted"],
  "checkout_protocols": [],
  "compliance": { "individual_consent": true, "no_collective_framing": true,
                  "concentration_cap": { "share": 0.30, "window_days": 90, "min_volume": 10 },
                  "matching_note": "https://operator.example/wish-endpoint/matching-note" },
  "retention_days_after_expiry": 90,
  "pseudonymization": "buyers and members are shown by pseudonym until acceptance",
  "authorization_server": "/.well-known/oauth-authorization-server"
}
```

---

## 15. Privacy and data minimization

### 15.1 Buyers and members

A wish MUST NOT expose the buyer's personal data (name, email, address, phone) to anyone before acceptance. On the public wall, a member is shown by pseudonym only.

### 15.2 Sellers

Sellers MAY appear under a pseudonym; the operator keeps the binding to their identity for disputes and tax reporting.

### 15.3 Retention

- Wishes SHOULD be retained no longer than 90 days after `expires_at`, or the period tax law requires, whichever is longer.
- Wishes MUST be deletable on request (GDPR Art. 17).
- A member MAY withdraw a declared wish at any time.

### 15.4 No PII to unaccepted sellers

A seller whose offer is not accepted MUST NOT receive any personal data about the buyer. Only the accepted seller receives what fulfillment requires, at settlement.

---

## 16. Open questions

1. **Federation.** Can a wish posted to operator A be discoverable by sellers of operator B, and under what trust model?
2. **Offer binding period.** Should the default offer validity be specified, or left to operators?
3. **Proof attestation.** Who attests proof levels of 3 and above: operator spot checks, third-party attestors, or seller-staked slashing?
4. **Mandate caps.** What aggregate cap makes a portfolio of standing wishes feel safe to a buyer?
5. **Depth of the standing book.** Should sellers see how much standing demand sits at a price point, or does that leak information against buyers?
6. **Declared-to-seller bridge.** Should sellers ever see declared wishes, for example as non-binding "interest" without the ability to offer? If so, how is it kept from becoming unsolicited outreach?
7. **Conditional cluster fills.** Should sellers be able to make minimum-quantity offers, and what does each buyer consent to then?
8. **Webhook signatures.** Is an HMAC over the body enough, or should events adopt HTTP Message Signatures (RFC 9421)?

---

## Annex A — Reference implementation

RINA (wishrina.com) is the reference implementation. At the time of writing it runs as a **private, invitation-only beta and is not publicly reachable**; the endpoints in this document are those it implements. Its status by section:

| Section | Status |
|---|---|
| §4.1 Declared tier, §6.1 publication, §7.1 wall search, §7.2 joining | Live in the private beta |
| §4.3 Engagement on declared wishes (mandate-backed) | Live in the private beta; payment provider in test mode |
| §6.2 Completeness gate, §6.3 clarification | Live |
| §7.3 Price oracle | Live; market prior covers a limited set of categories (`no_benchmark` elsewhere) |
| §8 Deposit rail (hand-off, mandate, just-in-time activation, reconciliation) | Live |
| §8.5 Single collateral (bundles, lots, hybrid cohort rule) | Live |
| §9 Offers, counter-offers, human acceptance | Live |
| §9.1 `checkout_handoff` | **Not implemented** — settlement is operator-hosted |
| §10 Supply side (keys, demand surface, clusters, opportunities, cluster and bundle offers, inventory) | Implemented; no external sellers during the beta |
| §12 Events | Buyer: `offer.received`, `offer.withdrawn`, `wish.expiring`, `deal.confirmed` and `market.price_reached` are implemented. Seller: all events are implemented. |
| §13 Identity (keys, Connect, RFC 9728/8414 discovery), MCP server for assistants | Live |
| §14.3 Concentration cap | Enforced at the API boundary |
| §14.4 Matching note | Published (`matching-note-rina.md`, alongside this document) |
| §14.5 Manifest | **Not served yet** |
| §15.3 Retention purge of non-test wishes | **Not implemented**; test wishes are purged after 24 h |

## Annex B — Changes from v0.5

- The declared tier (§4.1), engagement (§4.3), wall search and joining (§7.1, §7.2), and members-only wall writes (§13.3) are new.
- The completeness gate applies before money, not before publication (§6.2).
- `checkout_handoff` is OPTIONAL. Operator-hosted settlement is conforming (§2.3).
- The display rule for aggregate demand is new (§14.2).
- The manifest gets a fixed location (§14.5). The matching note stays a MUST and now also covers ranking and price-ordered displays (§14.4).
- Test wishes: "purged automatically", instead of a fixed 7 days (§4.4).
- The extension identifier becomes `wish_endpoint/0.6`.
- Dated examples, operator-specific URLs and the 2026 rollout plan are removed.

## Annex C — Horizon presets

Operators MAY present the horizon as plain choices. The reference implementation offers four, and maps them as follows:

| Preset (days) | Label shown to the buyer | `horizon` |
|---|---|---|
| 7 | Within the week | `now` |
| 30 | Within the month | `flexible` |
| 90 | Within 3 months | `flexible` |
| 365 | No hurry | `standing` |

The reference implementation stores the number of days on declared wishes and does not yet record the mapped `horizon`.

---

## License

Copyright © 2026 Marc Goudet.

- **The text of this document** is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0): <https://creativecommons.org/licenses/by/4.0/>. You may share and adapt it, including commercially, provided you give appropriate credit to the author, link to the license and indicate if changes were made.
- **Code samples, JSON examples and schemas** in this document and in its accompanying repository are licensed under the Apache License, Version 2.0: <https://www.apache.org/licenses/LICENSE-2.0>.
- **Names.** Neither license grants any right to use the names "WishEndpoint" or "RINA" as trademarks.
