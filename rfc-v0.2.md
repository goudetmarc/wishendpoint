# RFC: WishEndpoint — A Buyer-Pull Extension for Agentic Commerce

**Author:** Marc Goudet (RINA)
**Status:** Draft
**Version:** 0.2
**Date:** April 19, 2026
**Target protocol:** ACP (`rfc.extensions.md`, spec/2026-01-30)
**Compatible with:** UCP (capability negotiation layer)
**License:** Apache 2.0

---

## Abstract

The Agentic Commerce Protocol (ACP) and the Universal Commerce Protocol (UCP) define how AI agents interact with sellers. Both are seller-push: a seller exposes a checkout surface, an agent initiates a CreateCheckoutRequest, the transaction completes.

This RFC proposes **WishEndpoint** — an ACP extension that inverts the direction of the handshake. A buyer (through their agent) publishes a structured purchase intent ("wish") to a WishEndpoint, and compatible sellers respond with competing offers. The buyer's agent selects, negotiates if needed, and proceeds to a standard ACP checkout on the chosen seller.

WishEndpoint does not replace ACP. It adds a new primitive — **pre-checkout intent capture** — that sits before the existing seller-push flow. It uses ACP's own extension mechanism (`rfc.extensions.md`) and capability negotiation (`rfc.capability_negotiation.md`), so ACP-compatible implementations can adopt it incrementally.

A reference implementation is available at RINA (private beta).

---

## 1. Motivation

### 1.1 What seller-push handles well

ACP and UCP are optimized for the case where supply is abundant and the buyer's primary job is discovery. Both protocols assume:

1. The seller has listed inventory.
2. The buyer (via an agent) discovers that inventory.
3. The transaction is a function of price + availability + fit.

For the vast majority of commodity commerce, this works.

### 1.2 What seller-push handles poorly

Three classes of commerce transactions do not fit the seller-push model cleanly:

**a. Scarcity-driven markets.** Rare sneakers, vintage watches, limited fashion archive, collector items. The buyer knows exactly what they want. Listed inventory is thin or absent. Price discovery is opaque and often set unilaterally by the seller.

**b. Conditional purchases.** The buyer has requirements that cannot be expressed as a catalog filter: ethical sourcing, specific provenance, non-counterfeit guarantee, repairability, specific condition. Today the buyer must manually inspect and message each seller.

**c. Latent / aggregated demand.** A buyer willing to pay above market for a specific item cannot signal that willingness without committing to an existing listing. Multiple buyers with the same latent demand have no mechanism to be matched with a seller who would fulfill their collective demand.

Each of these cases requires the **buyer to publish intent first**, and the seller to respond. This is the inverse of ACP's current flow.

### 1.3 What WishEndpoint adds

WishEndpoint introduces a minimal, composable primitive:

```
Buyer's agent  →  POST /wishes  →  WishEndpoint  →  Sellers query & respond
                                                 ↓
                                      Buyer's agent receives offers
                                                 ↓
                                  Buyer selects → Standard ACP checkout
```

The wish itself is a structured JSON document. The sellers' responses are bounded offers. The buyer's agent selects a winner and hands off to the existing ACP checkout flow, which is unchanged.

WishEndpoint handles only the phase that ACP does not address: the exchange of intent and competing offers before any checkout is initiated.

---

## 2. Relationship to the ACP ecosystem

### 2.1 ACP extension compliance

This RFC is designed as an ACP extension per `rfc.extensions.md` (spec/2026-01-30). It follows the extension conventions:

- Advertised via `capabilities.extensions` in the seller manifest
- Namespaced as `wish_endpoint/v0.2`
- Optional — sellers and agents can opt in independently
- Negotiated through `rfc.capability_negotiation.md` handshake

A seller that does not advertise `wish_endpoint/v0.2` is simply not visible to buyer agents using this extension. The rest of ACP continues to function identically.

### 2.2 UCP compatibility

UCP uses OAuth 2.0 + AP2 + A2A + MCP. WishEndpoint does not depend on ACP-specific primitives beyond the extension manifest. A UCP-compatible seller can expose the same `/wishes` endpoint through their own OAuth-protected surface. The wish schema and offer schema are transport-agnostic.

### 2.3 What this RFC is NOT

- **Not a replacement for ACP checkout.** Checkout remains ACP-native.
- **Not a payment protocol.** Payments go through AP2 or the seller's existing stack.
- **Not a seller-side change to checkout UI.** Sellers expose one new endpoint; everything else is unchanged.
- **Not a group-buying mechanism at the protocol level.** Group coordination is a platform-specific implementation detail, not part of this RFC.

---

## 3. Core primitives

### 3.1 The Wish

A wish is a structured buyer intent published to a WishEndpoint. Minimum schema:

```json
{
  "wish": {
    "id": "wish_7f3a2b1c9d4e",
    "created_at": "2026-04-19T14:32:00Z",
    "expires_at": "2026-04-26T14:32:00Z",
    "agent": {
      "platform": "claude.ai",
      "version": "4.7"
    },
    "product_intent": {
      "category": "sneakers",
      "brand": "Nike",
      "model": "Air Max 95 OG Neon",
      "variant": { "size_eu": 42, "condition": "new" },
      "free_text": "Original 1999 release preferred, willing to consider 2025 reissue"
    },
    "price": {
      "currency": "EUR",
      "max_unit_price": 180,
      "market_price_estimate": 250
    },
    "conditions": {
      "ethical_sourcing": ["authentic", "no_counterfeit"],
      "fulfillment": {
        "delivery_country": "FR",
        "max_delivery_days": 10
      }
    },
    "commitment": {
      "deposit_held": true,
      "deposit_amount": 20,
      "deposit_currency": "EUR",
      "deposit_token": "dep_tok_xyz"
    },
    "privacy": {
      "buyer_pseudonym": "buyer_9a7b",
      "pii_hidden_until_acceptance": true
    }
  },
  "capabilities": {
    "extensions": ["wish_endpoint/v0.2"],
    "checkout_protocols": ["acp", "ucp"]
  }
}
```

Required fields: `id`, `created_at`, `expires_at`, `product_intent.category`, `price.currency`, `price.max_unit_price`, `capabilities.extensions`.

Optional fields: everything else. Platforms extend freely via a `x_extensions` object.

### 3.2 The WishOffer

A seller's response to a wish. Minimum schema:

```json
{
  "wish_offer": {
    "id": "offer_4b8c1d2e9f3a",
    "wish_id": "wish_7f3a2b1c9d4e",
    "seller": {
      "id": "seller_kenji",
      "pseudonym": "K_Vintage",
      "trust_score": 0.98,
      "completed_deals": 340
    },
    "price": {
      "currency": "EUR",
      "unit_price": 168
    },
    "conditions": {
      "authenticity_certified": true,
      "fulfillment_days": 5,
      "return_policy": "14_days"
    },
    "validity": {
      "expires_at": "2026-04-20T14:32:00Z"
    },
    "checkout_handoff": {
      "protocol": "acp",
      "create_checkout_url": "https://kenji-shop.com/acp/checkout/create",
      "sku": "nike_airmax95_neon_42"
    }
  }
}
```

The `checkout_handoff` block is the critical interop: once the buyer's agent accepts the offer, it calls the seller's existing ACP (or UCP) checkout endpoint to complete the transaction. WishEndpoint ends here.

### 3.3 The WishEndpoint

A HTTP/JSON endpoint exposed by a WishEndpoint-compatible platform (such as RINA) that accepts wish publications and relays them to subscribed sellers. Two roles coexist:

- **Publishing role:** buyers' agents POST wishes.
- **Subscribing role:** sellers GET or stream wishes matching their capabilities and respond via POST offers.

A single WishEndpoint operator (e.g., RINA) hosts the registry. Multiple WishEndpoint operators can federate — this RFC does not mandate a single registry.

---

## 4. Protocol flow

### 4.1 Happy path

```
[1] Buyer's agent               [2] WishEndpoint            [3] Seller
    POST /v1/wishes             validates wish,             polls or subscribes
    ────────────▶               returns wish_id             to matching wishes
                                ◀────────────────           ◀────────────────
    Agent receives wish_id
                                WishEndpoint fans out
                                the wish to subscribed
                                sellers matching the
                                product_intent category
                                ────────────▶

                                                            Seller's agent or
                                                            backend reviews wish,
                                                            computes offer,
                                                            POST /v1/wishes/{id}/offers
                                                            ◀────────────────

[4] Buyer's agent               WishEndpoint relays offers
    GET /v1/wishes/{id}/offers  to the buyer's agent
    ◀────────────▶

    Agent presents offers to
    buyer, buyer selects one

[5] Buyer's agent               POST offer acceptance
    accepts offer_4b8c...       ────────────▶
    ────────────▶

                                WishEndpoint notifies the
                                seller, marks wish as
                                claimed.

[6] Buyer's agent               (Handoff to standard ACP flow)
    calls create_checkout_url   ────────────────────────────▶
    (standard ACP endpoint)
    ────────────▶
                                                            Seller processes
                                                            ACP CreateCheckout,
                                                            returns cart state
                                                            ◀────────────────

                                (Standard ACP CompleteCheckout follows)
```

### 4.2 Failure modes

- **No offer received by `wish.expires_at`** → wish expires, deposit refunded.
- **Buyer rejects all offers** → wish marked declined, deposit refunded.
- **Seller offer expires before acceptance** → offer withdrawn, buyer sees remaining offers.
- **ACP checkout fails after offer accepted** → seller's standard ACP cancellation flow, wish reopens or closes per operator policy.

### 4.3 Capability negotiation

Per `rfc.capability_negotiation.md`, a WishEndpoint advertises its supported extensions via:

```json
{
  "capabilities": {
    "protocol": "acp/2026-01-30",
    "extensions": [
      { "name": "wish_endpoint", "version": "0.2" },
      { "name": "ethical_criteria", "version": "0.1" },
      { "name": "smart_deposit", "version": "0.1" }
    ]
  }
}
```

Sellers include the same block in their manifest. An agent matching a buyer wish to sellers MUST filter by capability overlap.

---

## 5. Compliance and governance primitives

WishEndpoint introduces buyer-initiated intent at protocol scale. This creates regulatory surface area not present in seller-push flows. This RFC defines four compliance primitives that operators MUST implement or declare explicit waiver of.

### 5.1 Individual buyer consent

A wish represents the intent of a single buyer. If an operator aggregates wishes (a group-buying overlay, for example), each buyer in the aggregate MUST individually consent to the final transaction price at the moment of offer acceptance. Delegated or representative acceptance on behalf of other buyers is not permitted at the protocol level.

This aligns with EU Directive 2011/83/EU (Consumer Rights Directive) and French Code de la consommation L.111-1 on informed consent to final price.

### 5.2 No collective price framing

WishEndpoint operators MUST NOT display to a buyer a price comparison of the form "you would pay X alone, you pay Y in a group." Such framing can be interpreted as incitement to concerted practice under Article 101 TFEU and Article L.420-1 of the French Code de commerce.

Acceptable framings: volume pricing, wholesale pricing unlocked at N+ buyers, or simply the offered price in context. Unacceptable framings: comparative savings statements between individual and aggregated scenarios.

### 5.3 Seller concentration cap

To avoid a single seller capturing a disproportionate share of wish fulfillment in a given product category (a vector for economic dependency risk under L.420-2 al.2), operators SHOULD enforce a concentration cap on sellers. The reference implementation caps a seller at 30% of fulfilled deals per category over a rolling 90-day window, with the cap activating only above a minimum market volume (e.g., 10 fulfilled deals per category per window).

### 5.4 Non-optimization for lowest price

The matching and clustering algorithms of a WishEndpoint operator SHOULD NOT optimize on a "lowest price" variable. Matching SHOULD be semantic (product identity, variant, conditions), not financial. The price is a consequence of the match, not its target.

Operators MUST publish an algorithm design note describing the variables their matching and clustering algorithms optimize for. The reference implementation's note is available at [rina.io/legal/algorithm-design-note.md](#).

### 5.5 Transparency

WishEndpoint operators MUST expose a public manifest listing:

- Supported extensions and versions
- Operator's jurisdiction
- Compliance primitives enforced (sections 5.1–5.4)
- Data retention policy for wishes
- Pseudonymization policy for buyers and sellers

---

## 6. Privacy and data minimization

### 6.1 Buyer identity

A wish MUST NOT contain the buyer's personal identifiable information (name, email, address, phone) until the buyer's agent explicitly accepts an offer and the ACP checkout handoff occurs. During the wish-to-offer phase, the buyer is identified by an opaque pseudonym (`buyer_pseudonym`).

### 6.2 Seller identity

Sellers MAY expose a pseudonym or a real name. If pseudonymized, the operator MUST preserve the binding with the real identity for dispute resolution and tax reporting.

### 6.3 Retention

Wishes SHOULD be retained by the operator for no longer than 90 days after `expires_at`, or the retention period required by applicable tax law, whichever is longer. Wishes MUST be deletable on buyer request under GDPR Article 17.

### 6.4 No PII leakage to unaccepted sellers

A seller who submits an offer that is not accepted MUST NOT receive any PII about the buyer. Only the winning seller, at the moment of ACP checkout handoff, gains access to the information needed for fulfillment.

---

## 7. Authentication

WishEndpoint defines two authentication tiers for the `POST /v1/wishes` endpoint:

### 7.1 Test tier

- **API key prefix:** `rina-test-*`
- **Deposit requirement:** NONE — `deposit_token` is optional and ignored
- **Rate limit:** 100 requests/hour per IP address
- **Wish visibility:** wishes created in test tier carry `test_mode=true` and are isolated from the production marketplace
- **Data retention:** test wishes are automatically purged after 7 days
- **Use case:** agent developers prototyping, hackathons, integration testing

A shared public test key (`rina-test-pk-public-00000`) is available for sandbox experimentation. It has the same rate limits but is bucketed per IP to prevent abuse.

### 7.2 Production tier

- **API key prefix:** `rina-prod-*`
- **Deposit requirement:** `deposit_token` MUST be present and valid (Stripe PaymentIntent with `capture_method: 'manual'`)
- **Rate limit:** 10 requests/hour per API key
- **Wish visibility:** wishes appear on the live marketplace and are matchable by sellers
- **Data retention:** per operator policy (RINA: 90 days after `expires_at`)
- **Use case:** live agent commerce integrations

Production keys are issued per-agent. Contact the operator (e.g., RINA) to request a production key.

### 7.3 Rate limit headers

All responses from `POST /v1/wishes` include:

```
X-RateLimit-Limit: <max_per_hour>
X-RateLimit-Remaining: <remaining>
Retry-After: <seconds_until_reset>  (only on 429)
```

---

## 8. Example flows

### 8.1 Create a test wish (curl)

```bash
curl -X POST https://rina.io/api/v1/wishes \
  -H "Content-Type: application/json" \
  -H "X-Agent-Key: rina-test-pk-public-00000" \
  -d '{
    "product_intent": {
      "category": "sneakers",
      "brand": "Nike",
      "model": "Air Max 95 OG Neon"
    },
    "price": {
      "currency": "EUR",
      "max_unit_price": 180
    },
    "expires_at": "2026-05-01T00:00:00Z",
    "buyer_conditions": ["authentic", "no_counterfeit"],
    "negotiation": {
      "mode": "open",
      "max_rounds": 3
    },
    "capabilities": {
      "extensions": []
    }
  }'
```

### 8.2 Successful response (201)

```json
{
  "wish_id": "wish_7f3a2b1c9d4e",
  "created_at": "2026-04-20T14:32:00Z",
  "expires_at": "2026-05-01T00:00:00Z",
  "status": "active",
  "test_mode": true,
  "public_url": "https://rina.io/wishes/wish_7f3a2b1c9d4e",
  "warnings": []
}
```

### 8.3 Error: comparative price framing (400)

```json
{
  "error": {
    "code": "COMPARATIVE_PRICE_FRAMING",
    "message": "Field 'savings_vs_market' constitutes comparative price framing (RFC §5.2). Remove this field."
  }
}
```

### 8.4 Error: rate limit exceeded (429)

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Try again in 1842 seconds."
  }
}
```

---

## 9. Reference implementation

A reference implementation of WishEndpoint v0.2 operates at RINA (private beta). It includes:

- A public POST `/v1/wishes` endpoint (OpenAPI spec at `/v1/openapi.yaml`)
- A seller subscription SDK in TypeScript
- An example buyer agent integration for Claude and ChatGPT
- The compliance primitives of section 5 enforced end-to-end
- A testing sandbox for agent developers

Source: [github.com/rina-commerce/wish-endpoint](https://github.com/rina-commerce/wish-endpoint)

---

## 10. Open questions

This is a draft RFC. The following questions are open and invited for community input:

1. **Federation.** Should multiple WishEndpoint operators be able to federate wishes (a wish posted to operator A is discoverable to sellers of operator B)? If yes, what trust model?
2. **Offer binding period.** Is 24 hours a reasonable default for offer validity? Should operators be free to set their own?
3. **Deposit mechanism.** This RFC mentions a deposit token abstractly. Should it specify integration with AP2 directly, or remain payment-agnostic?
4. **Negotiation rounds.** This RFC describes offer → accept. Should it include counter-offer rounds at the protocol level, or leave that to operator-specific flows?
5. **Abuse prevention.** Buyers posting abusive or spam wishes are a DoS vector. Should the RFC specify a minimum deposit as a spam deterrent, or leave that to operators?

---

## 11. Rollout plan

**Phase 1 (Q2 2026) — Publication.**
- Publish this RFC at `github.com/rina-commerce/wish-endpoint`
- Open issues on `agentic-commerce-protocol/agentic-commerce-protocol` referencing this extension
- Engage ACP and UCP working groups for feedback

**Phase 2 (Q3 2026) — Reference implementation.**
- Ship RINA WishEndpoint v0.2 endpoint as described in section 9
- Onboard first 10 sellers (PROs in sneakers/watches/fashion archive categories)
- Publish SDK

**Phase 3 (Q4 2026) — Agent integrations.**
- Work with Claude, ChatGPT, and Gemini teams to add WishEndpoint as a capability in their agentic commerce surfaces
- First real agent-posted wishes end-to-end

**Phase 4 (2027) — Standardization.**
- Submit to ACP as formal extension
- Co-specification with UCP if convergence is reached
- Potential independence as a sibling protocol if convergence fails

---

## 12. Acknowledgments

This RFC builds on the foundational work of the ACP community (OpenAI, Stripe) and the UCP community (Google, Shopify, coalition partners). WishEndpoint is intended as a complementary primitive, not a fork.

Specific inspiration from: the extension mechanism in `rfc.extensions.md` (ACP spec/2026-01-30), the capability negotiation pattern of `rfc.capability_negotiation.md`, and the open extensibility principles of UCP.

---

## Contact

Marc Goudet — [team@rina.io](mailto:team@rina.io)
RINA — RINA (private beta)

Feedback, issues, and contributions welcomed at [github.com/rina-commerce/wish-endpoint](https://github.com/rina-commerce/wish-endpoint).

---

**License:** This RFC is published under Apache 2.0. Reference implementation under the same license.

**Changelog:**
- v0.2.1 (2026-04-20): Added authentication tiers (§7), example flows with curl (§8). Renumbered sections 9–12. Moved to canonical location `DOCS/wishendpoint/rfc-v0.2.md`.
- v0.2 (2026-04-19): Full rewrite aligned to ACP spec/2026-01-30 and UCP compatibility. Added compliance primitives section (§5). Added privacy section (§6). Added rollout plan (§11).
- v0.1 (2026-04-15): Initial draft. Problem statement and high-level flow.
