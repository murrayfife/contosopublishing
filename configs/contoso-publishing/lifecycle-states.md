# Contoso Publishing lifecycle states

[← Back to Lifecycle States summary](../../data/lifecycle-states/index.md)

Contoso Publishing (CPUB) uses the following system-level lifecycle states to manage its product catalog through the publishing lifecycle. No custom lifecycle states are required — the 6 states below cover the full progression from manuscript development through market withdrawal.

## Applicable Lifecycle States

| Stage | State | Description | Active for Planning | Sales | Purchasing |
| ----- | ----- | ----------- | ------------------- | ----- | ---------- |
| 1 | [INDESIGN](../../data/lifecycle-states/records/INDESIGN.md) | Manuscript in development — not yet available for sale or inventory | No | Blocked | Blocked |
| 2 | [ACTIVE](../../data/lifecycle-states/records/ACTIVE.md) | Published and in-market — available for all transactions | Yes | Enabled | Enabled |
| 3 | [ONHOLD](../../data/lifecycle-states/records/ONHOLD.md) | Temporarily paused (reprint pending, rights review) — no new sales | Yes | Blocked | Enabled |
| 4 | [SUPERSEDED](../../data/lifecycle-states/records/SUPERSEDED.md) | Replaced by a newer edition — sell remaining stock, no restocking | No | Enabled (with warning) | Blocked |
| 5 | [ENDOFLIFE](../../data/lifecycle-states/records/ENDOFLIFE.md) | End of print run — sell remaining inventory only | No | Enabled | Blocked |
| 6 | [WITHDRAWN](../../data/lifecycle-states/records/WITHDRAWN.md) | Fully removed from market (rights expired, recall) — all blocked | No | Blocked | Blocked |

## Lifecycle Paths by Product Category

| Product Category | Item Group | Typical Path | Notes |
| ---------------- | ---------- | ------------ | ----- |
| Books / Textbooks | BOOKS | INDESIGN → ACTIVE → SUPERSEDED → ENDOFLIFE | New editions trigger SUPERSEDED on the prior edition |
| E-Books | EBOOKS | INDESIGN → ACTIVE → SUPERSEDED → WITHDRAWN | No physical stock to sell down, so skip ENDOFLIFE |
| Journals (print + digital) | JOURNL | ACTIVE → ENDOFLIFE | Journals stay ACTIVE while current; individual back-issues go ENDOFLIFE |
| Digital Content / Subscriptions | DIGCON | ACTIVE → WITHDRAWN | License products are either available or removed |
| Individual Articles | ARTICL | ACTIVE → WITHDRAWN | Pay-per-view articles are available or pulled |
| Advertisements | ADVERT | ACTIVE → WITHDRAWN | Campaign items are either active or pulled |
| Royalties | ROYALT | ACTIVE → WITHDRAWN | Service items tied to author contracts |
| Print Materials / Supplies | PRNTMT | ACTIVE → ENDOFLIFE | Consumables run down then discontinue |
| Professional Development | BOOKS | INDESIGN → ACTIVE → SUPERSEDED → ENDOFLIFE | Follows the standard book path |
| Equipment Manuals | BOOKS | INDESIGN → ACTIVE → SUPERSEDED → ENDOFLIFE | Updated when equipment models change |

## Example: Textbook Edition Cycle

```
TXT14010 "Barista Fundamentals, 5th Edition"
  INDESIGN   →  Manuscript in development, pre-orders not yet open
  ACTIVE     →  Published, available through all channels
  SUPERSEDED →  6th Edition released; 5th still ships until stock depletes
  ENDOFLIFE  →  Last units selling through, no reprint ordered
```
