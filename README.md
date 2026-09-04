# WishEndpoint

**A buyer-pull extension for agentic commerce.**

Agentic commerce protocols (ACP, UCP) are seller-push: the seller exposes a
checkout surface, the agent initiates. WishEndpoint inverts the handshake —
a buyer's agent publishes a structured, **deposit-backed purchase intent**
(a *wish*), and sellers respond with competing offers. Demand becomes the
signal; supply becomes the response.

The deposit is the heart of it: a card pre-authorization (never charged
without a human gesture) makes the intent *engaged* — a wish is not a
search query, it is demand a seller can safely invest in answering.

## Specifications

| Document | Scope | Status |
|---|---|---|
| [RFC v0.2](rfc-v0.2.md) | The pull primitive: wish schema, deposit token, offer flow, ACP extension framing | Draft — April 19, 2026 |
| [RFC v0.3](rfc-v0.3.md) | Negotiation (counter-offers), push notifications, the deposit rail as a normative component, OAuth discovery | Draft — September 1, 2026 |
| [RFC v0.4](rfc-v0.4.md) | The supply side: seller API keys, PII-safe demand feed, programmatic and cluster-level offers, seller push events | Draft — September 1, 2026 |
| [RFC v0.5](rfc-v0.5.md) | The demand side: the wish as a five-dimension contract (conditions/proof, standing wishes + mandate deposits, substitution policy, single-collateral principle) and §8 the agent-first price oracle (price_check) | Draft — September 4, 2026 |

v0.3 and v0.4 fold back what a production reference implementation
(RINA, private beta) answered: every normative element of the three
documents is implemented and running end-to-end — agent-created wishes,
OAuth-connected assistants, zero-gesture deposits under mandate,
counter-offer rounds, signed webhooks in both directions, and cluster
fan-out with compliance guards.

## Design positions

- **Buyer-pull, not seller-push** — the wish is the first-class object.
- **Engaged demand** — no deposit, no wish. Pre-authorization only;
  capture always requires the buyer's explicit confirmation.
- **The human gesture survives** — agents negotiate, humans commit.
- **PII-safe by construction** — sellers see pseudonyms until acceptance.
- **Push is a hint** — signed, at-least-once, but polling stays the source
  of truth; receivers are idempotent on `event_id`.

## License

Apache 2.0 — see [LICENSE](LICENSE).
