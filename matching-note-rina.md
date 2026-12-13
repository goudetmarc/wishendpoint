# RINA — Matching note (WishEndpoint §14.4)

**Operator:** RINA (wishrina.com), reference implementation of WishEndpoint 0.6.1
**Author:** Marc Goudet
**Date:** December 13, 2026
**License:** CC BY 4.0

WishEndpoint requires each operator to publish the variables its matching, clustering and ranking use, and how each weighs (§14.4). This note does so for RINA, as the code runs on the date above.

The principle: **a match is about the product, the buyer's conditions and the seller's ability to serve them.** Price is a consequence of a match, never its target. Nothing below ranks buyers against each other by what they would pay. A seller's price that falls below the buyer's own price earns no extra ranking.

---

## 1. Searching the wall (declared wishes)

`GET /v1/wall/search` answers "does anyone already want this?".

- **Input:** the words of the question. Accents, case and common filler words are ignored.
- **Matched against:** each open wish's brand, official model, the buyer's own words, and its category.
- **Exact vs close:**
  - a wish is an **exact** match when every meaningful word of the question appears in it;
  - it is a **close** match when only some do.
- **Order:**
  1. number of words matched;
  2. then the number of members who joined the wish;
  3. then the most recent first.
- **Not used:** price, the author, any personal data.

## 2. Bringing wishes together after publication

Right after a declared wish is published, an agent identifies the official product from the buyer's words: brand, model, category, a reference image and a store reference price.

It then looks for **twins**: other open wishes for the same official product.

- **Rule:** same brand and same model, punctuation and case aside.
- Only other members' wishes count, never the author's own.
- Test wishes are only matched with test wishes.
- Both sides are told: the new author hears that N members want it too, and each of them hears that someone new does.

- **Not used:** price, the author's history, any personal data. The store reference price is shown for context and plays no part in the matching.

## 3. Demand clusters (engaged wishes)

Clusters group engaged wishes that ask for the same thing, so a seller can answer them together (RFC §10.2, §10.5).

- **Deterministic clusters:** same normalized product.
- **Semantic clusters:**
  - each wish's text is embedded (Mistral, 1024 dimensions);
  - two wishes are linked when their cosine similarity is **above 0.85**;
  - linked pairs are merged transitively.
- **Deduplication:** a cluster whose wishes are all contained in a larger one is dropped.
- **Excluded:** test wishes, and wishes without a positive price.
- **Not used:** the price level. A wish's price only enters the cluster's displayed range and total.

## 4. Opportunities for a seller

`GET /v1/market/opportunities` ranks, for one seller, the engaged wishes its declared inventory can serve (RFC §10.3).

### Similarity

Each inventory item and each wish are compared by embedding cosine similarity.

| Band | Threshold | Meaning |
|---|---|---|
| Direct | ≥ 0.75 | The item plainly serves the wish |
| Substitute | ≥ 0.65 (≥ 0.70 in electronics), same category | An adjacent product, worth a human look |

The wish's substitution policy moves the substitute floor (RFC §5.6):
- `strict` closes the substitute band (only direct matches);
- `same_family` keeps the calibrated floors above;
- `open` lowers them by 0.05, never below 0.60, because the buyer invited suggestions.

At most 8 substitutes are returned, so they never bury direct matches.

The thresholds were calibrated on production data. At 0.55, a music sampler was proposed as a substitute for a laptop.

### Score

Each opportunity gets a score between 0 and 1, shown with a plain-language rationale:

| Term | Weight | What it measures |
|---|---|---|
| Similarity | 40 % | How well the item matches the wish |
| Price fit | 30 % | Whether the buyer's own price covers the seller's price. It equals 1 when the buyer's price covers it, and decreases in proportion to the gap when the seller is above. **A seller price below the buyer's price scores no higher than one exactly at it.** When the seller has not given a price, it is 0.7. |
| Uncontested | 15 % | Fewer competing offers already on the wish rank higher |
| Reliability | 10 % | The buyer's pseudonymous record: 0.6 after a payment abandoned following acceptance; 1 when the buyer chose their deposit deliberately; 0.8 otherwise |
| Freshness | 5 % | 1 under 24 h, 0.85 under a week, 0.7 after |

- **Conditions:** when a wish has hard conditions and the price is already fair, the rationale tells the seller to win on proof rather than price (RFC §5.4).
- **Seller-side bundle opportunities:** the score is multiplied by 0.9, because sourcing items the seller does not stock costs them work.

## 5. Similar demand shown to a buyer

For an engaged wish, RINA can show similar demand on the market (`/v1/wishes/{id}/alternatives`):
- the products other buyers asked for;
- their prices;
- the prices actually reached on similar finished deals.

**How:**
- **Selection:** embedding cosine similarity **≥ 0.70**.
- **Identity:** never shown.
- **Purpose:** this is a price benchmark, not a substitution. Nothing is proposed in place of the buyer's product (RFC §5.6).

## 6. What a buyer sees in price order

- **Offers on a wish** are listed to the buyer **from the lowest offered price to the highest**. This orders a buyer's own offers for reading; it does not decide which sellers see the wish or which offers are made.
- **Nothing else** shown to a buyer is ordered by price.

## 7. What is never used

- Buyers' names, contact details or any personal data, in any matching or ranking.
- What other buyers would pay, as a lever on a given buyer. Aggregate prices of joined members are shown only under the display rule of RFC §14.2.
- The lowest price as an objective: no computation above rewards a lower price for its own sake.

---

This note describes the implementation as of the date above. It will be republished whenever one of these variables or weights changes.
