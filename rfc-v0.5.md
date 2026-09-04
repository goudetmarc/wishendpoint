# RFC: WishEndpoint v0.5 — The Demand Side: the wish as a multi-dimensional contract

Status: DRAFT
Author: Marc Goudet
Date: 2026-09-04
Supersedes: extends v0.4 (supply side); v0.2 §4 (wish object), v0.4 §4quater (completeness gate)

---

## Abstract

v0.2 defined the wish as a funded intention: product, budget, deposit. v0.4
gave sellers a programmatic answer surface. This draft closes the gap those
two left open: a wish is not a point (product, price) — it is a **contract
with five dimensions**, and the deposit is the **single collateral of that
contract**, not of each of its possible exits.

The five dimensions:

1. **Price** — the budget, read against the market prior.
2. **Conditions** — hard vs negotiable non-price requirements, with proof.
3. **Patience** — the time horizon the buyer accepts.
4. **Substitutability** — how far from the named product an offer may stray.
5. **Engagement** — solo, or committed to a collective exit (cohort, bundle).

Every dimension changes what a conforming seller response looks like. None of
them is an edge case: they are the coordinates every real wish already has,
whether the protocol records them or not. When the protocol does not record a
dimension, the market fills it in with a default the buyer never chose — and
that default is where trust leaks.

## 1. Motivation: four buyers the protocol currently mishandles

**The moral buyer.** Wants the product at roughly market price, but with hard
ethical requirements (origin, labor, materials). Price is NOT their
adjustment variable — conformity is. Today RINA stores their conditions in
four places with two incompatible taxonomies, exposes them to sellers as
decorative badges only, scores opportunities without them, and accepts
`conditions_met` declarations without any verification. The clearest, safest
buyer on the market is invisible as such.

**The patient buyer.** Wants the product at a near-impossible price and will
wait six months. This is a **patient limit order**: it should not match
against the current flow but against *events* — clearances, end-of-line,
a seller in a hurry. Today it gets the same 14-day lifetime and the same
urgency treatment as everyone else, and its deposit pre-auth silently dies at
~day 7 while its status still reads `secured`.

**The flexible buyer.** Would accept an equivalent product, but was never
asked. Today sellers can push `substitute` offers (0.65–0.75 similarity band)
to every wish, without buyer consent — and strict buyers get noise while open
buyers get no proactive suggestions.

**The collective buyer.** Is invited to join a cohort or a bundle around an
offer already in motion, and asks the right question: *what happens to my
deposit?* Today the cohort path answers it three wrong ways (second orphan
PaymentIntent, fictional `secured` without Stripe, wish still offerable solo
while committed to the vote).

## 2. Dimension: conditions (hard / negotiable / proof)

A wish carries `conditions[]`, each:

```json
{
  "key": "made_in_eu",
  "hard": true,
  "required_proof_level": 3
}
```

Normative rules:

- **One taxonomy.** A single registry of condition keys (the `wish_conditions`
  table's string keys). Numeric-id taxonomies are retired.
- **Hard conditions gate offers server-side.** An offer that declines a hard
  condition is rejected at the API with `409 CONDITION_HARD_DECLINED` — the
  same guard family as `rejected_wish_not_active`. Negotiable conditions may
  be declined; the decline is carried on the offer for the buyer to weigh.
- **Proof levels are the negotiation axis.** `required_proof_level` 0–5
  (0 declaration · 1 brand statement · 2 invoice · 3 certificate ·
  4 third-party audit · 5 chain-of-custody). A seller *raises proof* instead
  of *lowering price*.
- **Conditions enter the opportunity score.** When the wish budget sits at or
  above the market prior (price-fit is already won), the score reweights:
  part of the `priceFit` weight transfers to a `conformity` term. The
  rationale string tells the seller the truth: *"price is fair — win on
  proof."*
- **Conditions travel on the read surface.** `/v1/market/wishes` and cluster
  payloads include `conditions[]`; an agent seller that cannot see them
  cannot conform to them.

## 3. Dimension: patience (the standing wish)

A wish declares a `horizon`:

- `now` — match against the live flow (current default behavior).
- `flexible` — current `urgency_level` semantics.
- `standing` — a patient limit order; `expires_at` may extend to months.

Classification MAY be automatic: when the budget falls far below the market
prior's fair band (the prior knows), the platform proposes `standing` at the
completeness gate — *"this price is rare; are you willing to wait for it?"* —
turning an unrealistic wish into an honest patient one instead of refusing it.

Standing wishes route differently:

- **No urgency signaling.** They do not blink, do not count against
  freshness decay, do not clutter the live feed. Sellers query them
  explicitly (`?horizon=standing`) or meet them through event matching.
- **Event matching.** Standing wishes are the natural counterparty of demand
  shocks the platform already models (sales periods, end-of-line, launches —
  the Tokamak's market moods are the simulation of exactly this). A seller
  clearing stock queries standing demand first: it is the deepest, cheapest
  book on the market.

### 3.1 The deposit problem, solved by mandate

A card pre-authorization lives ~7 days. A standing wish lives months. The
resolution is **not** holding the pre-auth — it is minting it **just in
time**:

- A standing wish is backed by a **deposit mandate** (`deposit_mandates`:
  saved payment method, per-wish and aggregate caps, its own expiry) instead
  of a live pre-auth.
- When a serious match arrives (seller commits an offer within the wish's
  terms), the platform mints a fresh pre-auth off-session via the mandate
  (`authorizeFromMandate()`), and only then does the acceptance window open.
- The deposit signal is renamed honestly for this class:
  `deposit: activable` (mandate-backed) vs `deposit: held` (live pre-auth).
  Sellers see which one they are dealing with. An activable deposit backed by
  a valid mandate with sufficient cap is a *stronger* signal than a held
  pre-auth about to silently expire.
- Independently of standing wishes, a reconciliation job MUST verify live
  pre-auth state and never let `secured` outlive the PaymentIntent.

## 4. Dimension: substitutability (consent before suggestion)

A wish declares `substitution_policy`:

- `strict` — this exact product. The substitute opportunity band is **closed**
  for this wish; substitute offers are rejected server-side.
- `same_family` — same brand/line, equivalent spec (default when unspecified;
  matches today's implicit behavior but is now visible and changeable).
- `open` — anything that serves the underlying need.

The completeness gate asks it naturally ("This exact model, or would an
equivalent do?") — one more engaging question, which is the entry-side thesis
of v0.4 §4quater. Effects:

- Opportunities' substitute band narrows/widens per wish policy instead of a
  global floor.
- `open` (and especially `open` + `standing`) wishes MAY receive proactive
  product suggestions — this is the only place buyer-facing suggestions are
  legitimate, because they were invited.
- "Similar demand" (other buyers' wishes as a price benchmark) is explicitly
  NOT substitution and stays as-is.

## 5. Dimension: price, restated

Nothing new to build — this dimension already exists (budget + market prior +
deposit-choice signal). What v0.5 adds is its *interaction* with the others:

- budget ≥ prior fair band + hard conditions → conformity-weighted scoring (§2);
- budget ≪ prior fair band → standing-wish proposal (§3);
- deposit percentage hand-tuned → the ×3 close-rate signal of v0.4 continues
  to ride on every projection.

## 6. Dimension: engagement — the single-collateral principle

**One deposit = one promise.** A wish's deposit collateralizes exactly one
execution path at any moment. Corollaries, all normative:

1. **The deposit never moves.** Joining a cohort or bundle does not create,
   duplicate, or transfer a PaymentIntent. The collective exit *reuses* the
   wish's own deposit at settlement (capture or refund per the member's
   vote) — which is what `finalizeCohortPayments()` already does correctly.
2. **No second hold, ever.** Any flow that mints an additional PI for an
   already-collateralized wish is a protocol violation (today:
   `create-cohort-deposit-intent`).
3. **No status without money.** `smart_deposit_status: 'secured'` may only be
   written by a flow that verified a live PI or a valid mandate (today
   violated by `quick-join` and `publish_sketch`).
4. **One path executable at a time.** While a wish is committed to a
   collective exit, either (a) it is suspended from the solo feed
   (`committed` semantics), or (b) it stays live under a **cascade** rule:
   the first path to conclude freezes the other — the mechanism
   `accept_lot_with_cascade` already implements for lots. (b) is preferred:
   it keeps liquidity while making double-settlement impossible.
5. **No duplicate commitments.** A buyer cannot hold two active engagements
   (solo wish, cohort membership, bundle item) for the same resolved product.
   The bundle path already enforces this at the sketch level
   (`create_bundle` rejects published/bundled sketches); cohorts must reach
   parity.

## 7. The wish object, v0.5 shape (delta over v0.2)

```json
{
  "product": { "...": "unchanged" },
  "budget": 850,
  "deposit": { "mode": "held | activable", "percent": 12 },
  "conditions": [ { "key": "made_in_eu", "hard": true, "required_proof_level": 3 } ],
  "horizon": "now | flexible | standing",
  "substitution_policy": "strict | same_family | open",
  "engagement": { "mode": "solo | cohort | bundle", "ref": null }
}
```

All new fields default to today's implicit behavior (`held`, no conditions,
`flexible`, `same_family`, `solo`), so v0.4 agents remain conforming.

## 8. Agent-first entry: the price oracle

The first thing a buyer's agent asks is never "buy this" — it is **"does
this product exist near this price?"**. Catalog-side agentic commerce
(browse-and-checkout rails) answers with listings. WishEndpoint answers
with what only engaged demand produces, and then offers the act that only
WishEndpoint permits: a funded intention.

`GET /v1/price-check?category&brand&model&target_price` — a **free read,
before any commitment**: no deposit, no wish row, agent-key or Connect
token auth. The response has three parts:

1. **Feasibility** — the prior's fair range (with its resolution `level`
   and `source`, per the honesty rule: a category guess is never presented
   as a model fact) and the **target percentile**: where the hoped-for
   price sits in the fair distribution (log-normal on the prior).
2. **Outlook** — the category's closing history: close rate and median
   days-to-deal over recent finished wishes (simulation rows excluded, as
   everywhere).
3. **Recommendation** — the protocol path, mapping directly onto the §1
   buyer cases:
   - `publish_now` (percentile ≥ 35): sellers can meet it today;
   - `raise_or_wait` (12–35): ambitious; raise toward the fair band or
     accept an event-driven close;
   - `stand` (< 12): a patient limit order — the §3 standing wish, with a
     long `expires_at` and a mandate-backed (`activable`) deposit;
   - `refine`: no prior resolves — route through the §4quater completeness
     gate before any money is engaged.

   Each recommendation carries the exact next call (the playbook
   convention of v0.4 §4ter).

The strategic claim: price_check is the **bridge between search-mode and
commitment-mode agents**. It answers the search question with oracle data
(demand-side, not scraped listings), then converts the intent into the
engagement rail. The MCP surface exposes it as the `price_check` tool and
instructs agents to call it before `wish_create`. A privacy-preserving
variant — the agent learns *fits / does not fit* without revealing the
target price — is specified by the ZK price-fit protocol
(DOCS/research/ZK-PRICEFIT.md) and reserved as a v0.6 extension.

## 9. Open questions

- OQ1 — Proof verification: who attests level ≥3 (certificates)? Platform
  spot-checks, third-party attestors, or seller-staked slashing?
- OQ2 — Mandate UX: what aggregate cap makes a standing portfolio feel safe
  ("at most €N reserved across all my standing wishes at any time")?
- OQ3 — Standing-wish pricing power: should the platform reveal to sellers
  *how deep* the standing book is at a price point, or is that information
  leakage against buyers?
- ~~OQ4 — Cascade vs suspension for cohort-enrolled wishes~~ **CLOSED by
  measurement** (ml/research/cohort_cascade.py, 2026-09-04, 20k cohorts per
  cell over a 4×4 sensitivity grid): cascade wins 13/16 cells on buyers
  served (calibrated cell 66.2% vs 50.4%, median 9 vs 14 days) but loses
  up to 9.8pts when cohorts are near-certain. Normative resolution: the
  HYBRID rule — cascade while the cohort is short of min_buyers,
  suspension the moment it reaches viability. Implemented.

## 10. Implementation status (RINA, 2026-09-04)

| Dimension | Organ | Status |
|---|---|---|
| Conditions storage | `wish_conditions` (`negotiable`, `required_proof_level`) | authority — fed by web preset AND v1 agent wishes (ethical_sourcing → hard) |
| Conditions in scoring/feed | `opportunities.ts`, `/v1/market/wishes` | live — feed carries `conditions[]`, opportunities carry them + 'win on proof' rationale |
| Hard-condition guard | offer API | live — 409 CONDITION_HARD_DECLINED on `/v1/market/offers`, `/api/offers`, `/api/seller/offers` (E2E 2026-09-04) |
| Market prior | `resolvePrior`, budget gauge | live in prod |
| Standing horizon | `horizon` (v1) → `specs.horizon` | live — out of the live feed, `?horizon=standing` patient book, MCP field (E2E 2026-09-04) |
| JIT deposit | `deposit_mandates` + `authorizeFromMandate()` | live — mandate accepted as standing collateral at creation (`deposit: activable`), pre-auth minted just-in-time at acceptance, 402 DEPOSIT_ACTIVATION_FAILED on failure |
| Pre-auth reconciliation | — | absent — **bug** (see BUGS.md) |
| Substitution policy | `specs.substitution_policy` (v1 `product_intent`) | live — per-wish floor in opportunities (strict closes the band), feed exposure, 409 SUBSTITUTION_NOT_ACCEPTED on declared substitutes (E2E 2026-09-04) |
| Single collateral (bundles/lots) | `create_bundle` guards, `accept_lot_with_cascade` | correct |
| Single collateral (cohorts) | `cohort-cascade.ts` hybrid rule | live — cascade below min_buyers, suspension at viability; solo acceptance departs the cohort (OQ4 closed by measurement) |
| Completeness gate | `assessWish` (v0.4 §4quater) | live — natural host for horizon + substitution questions |

The engineering is mostly **protocol wiring of organs that already exist**,
not new construction. The three BUGS.md entries dated 2026-09-04
(deposit-checkout charge, day-7 pre-auth death, cohort orphan PI) are
prerequisites: §6 is unenforceable while they stand.
