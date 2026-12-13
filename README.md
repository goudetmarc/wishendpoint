# WishEndpoint

**A buyer-pull extension for agentic commerce.**

Agentic commerce protocols (ACP, UCP) are seller-push: the seller exposes a checkout surface and the agent initiates. WishEndpoint inverts the handshake. A buyer, directly or through their agent, publishes a structured purchase intent, called a *wish*: the product, the buyer's own price, a time horizon and their conditions. Others who want the same thing can join it. Sellers respond with competing offers, and the buyer chooses.

A wish has two tiers:

- a **declared wish** is public, signed with a pseudonym, and carries no money. It is a signal of demand;
- an **engaged wish** is backed by a deposit — a reservation, never a charge — and is what sellers can act on.

The passage from one to the other is the buyer's engagement.

## Specification

**Current: [RFC v0.6.1](rfc-v0.6.1.md)** — December 13, 2026. It replaces all earlier drafts.

The reference implementation's matching note (§14.4) is [matching-note-rina.md](matching-note-rina.md).

| Version | Scope | Date |
|---|---|---|
| [v0.6.1](rfc-v0.6.1.md) | Resolves the v0.6 editor's notes. Publishing a matching note is a MUST and covers price-ordered displays. | 2026-12-13 |
| [v0.6](rfc-v0.6.md) | Consolidation of v0.2–v0.5. Adds the declared tier, wall search and joining. Makes the ACP checkout hand-off optional. | 2026-12-13 |
| [v0.5](rfc-v0.5.md) | The wish as a five-dimension contract; mandate-backed deposits; the price oracle | 2026-09-04 |
| [v0.4](rfc-v0.4.md) | The supply side: programmatic sellers, demand surface, cluster and bundle offers | 2026-09-01 |
| [v0.3](rfc-v0.3.md) | Counter-offers, push events, the deposit rail, OAuth 2.1 "Connect" | 2026-09-01 |
| [v0.2](rfc-v0.2.md) | The pull primitive | 2026-04-19 |

Earlier drafts are kept unchanged, as published, for the record.

## Design positions

- **Buyer-pull, not seller-push.** The wish is the first-class object.
- **Demand first, money when it matters.** A wish can be declared publicly without money, and engaged with a deposit when an offer is worth it. A deposit is a reservation only: nothing is captured without the buyer's explicit acceptance.
- **The human gesture survives.** Agents may negotiate; humans accept.
- **PII-safe by construction.** Buyers appear as pseudonyms until acceptance.
- **Push is a hint.** Events are signed and delivered at least once, but polling is the source of truth.

## Reference implementation

RINA ([wishrina.com](https://wishrina.com)) implements this specification. It is a **private, invitation-only beta and is not publicly reachable**. Annex A of the RFC states what it implements and what it does not yet implement.

## License

- **Specification text** (rfc-v0.6.md onwards, and the matching note): [CC BY 4.0](LICENSE-CC-BY-4.0). You may share and adapt it, including commercially, with attribution to Marc Goudet.
- **Code samples, JSON examples and schemas**: [Apache 2.0](LICENSE).
- **Drafts v0.2 to v0.5** were published under Apache 2.0 and remain under it.
- **Names**: neither license covers "WishEndpoint" or "RINA". See [TRADEMARKS.md](TRADEMARKS.md).

## Authorship and timestamps

Author: Marc Goudet. Every version in this repository is timestamped:

- OpenTimestamps receipts (anchored in Bitcoin) for each document, in [proofs/](proofs/);
- a French INPI e-Soleau deposit, **DSO2026050293**, filed on 2026-12-13.
