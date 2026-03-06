# Trade Agreements — Contoso Publishing

[← Back to Contoso Publishing](index.md) · [← Back to Index](../../index.md)

## Source

[Trade agreements data](../../data/trade-agreements/index.md) · [Definition](../../data/trade-agreements/_definition.md)

## Overview

Contoso Publishing (CPUB) maintains **33 active trade agreements** covering all customer segments. These agreements define fixed pricing, discounts, and wholesale licensing terms for institutional subscriptions, consortium members, bookstore trade, digital platform distribution, publishing house partnerships, individual subscribers, author copies, and intercompany transfers.

## Agreement Categories

| Category | Count | Type | Typical Discount | Key Customers |
| -------- | ----- | ---- | ---------------- | ------------- |
| Institutional Subscription | 9 | Sales price | 8–25% | Trey Research, NYCLD, Woodgrove, SPL |
| Consortium Cascade | 4 | Sales price | 25.46% | NYCLD member libraries |
| Bookstore Trade Discount | 5 | Sales line discount | 40–45% | Consolidated Messenger, Litware, Proseware |
| Digital Platform Licensing | 3 | Sales price | 65–72% | Relecloud, Fabrikam, Datum |
| Publishing House | 3 | Sales price | 50–61% | Southridge, VanArsdel, Alpine |
| Individual Subscription | 5 | Sales price | 10–23% | Print journal subscribers |
| Author Copies | 3 | Sales price | 50% + comps | Hoffman, Walsh, Chen |
| Intercompany Transfer | 1 | Sales price | Cost + 10% | Contoso Coffee (COCO) |

## Discount Stacking Rules

1. **Special pricing and discounts are mutually exclusive** — a single order line receives either a fixed agreement price or a percentage discount, never both
2. **Consortium cascades** — pricing flows from the NYCLD master agreement (TA10004) to member libraries; individual terms do not stack
3. **Promotional overlays** — WEB channel promotions are suppressed when contract or consortium pricing is active
4. **Multi-year locks** — 2-year agreements earn 5% commitment discount; 3-year agreements earn 5% plus a price escalation cap (≤ CPI or 3%)

## Term Distribution

| Term | Agreements | Payment Terms |
| ---- | ---------- | ------------- |
| 1 year | 15 | NET30, COD |
| 2 year | 7 | NET30, NET15 |
| 3 year | 7 | NET30, NET45 |
| Ongoing | 3 | NET30 |
| **Total** | **33** | |

## Full Agreement Listing

| Agreement ID | Customer | Category | Tier | Term | Effective Discount |
| ------------ | -------- | -------- | ---- | ---- | ------------------ |
| [TA10001](../../data/trade-agreements/records/TA10001.md) | [300005](../../data/customers/records/ACADEM/300005.md) Trey Research University | Institutional | Platinum | 3 yr | 25.46% |
| [TA10002](../../data/trade-agreements/records/TA10002.md) | [300001](../../data/customers/records/ACADEM/300001.md) Woodgrove University | Institutional | Gold | 2 yr | 16.40% |
| [TA10003](../../data/trade-agreements/records/TA10003.md) | [300003](../../data/customers/records/ACADEM/300003.md) Lamna Research Institute | Institutional | Gold | 2 yr | 19.01% |
| [TA10004](../../data/trade-agreements/records/TA10004.md) | [300020](../../data/customers/records/LIBRAR/300020.md) NYCLD | Institutional | Platinum | 3 yr | 25.46% |
| [TA10005](../../data/trade-agreements/records/TA10005.md) | [300017](../../data/customers/records/LIBRAR/300017.md) Seattle Public Library | Institutional | Gold | 2 yr | 20.54% |
| [TA10006](../../data/trade-agreements/records/TA10006.md) | [300019](../../data/customers/records/LIBRAR/300019.md) Bellows College Library | Institutional | Silver | 1 yr | 8.00% |
| [TA10007](../../data/trade-agreements/records/TA10007.md) | [300002](../../data/customers/records/ACADEM/300002.md) Northridge Culinary Academy | Institutional | Silver | 1 yr | 20.00% |
| [TA10008](../../data/trade-agreements/records/TA10008.md) | [300004](../../data/customers/records/ACADEM/300004.md) Pacific NW Coffee School | Institutional | Bronze | 1 yr | 15.00% |
| [TA10009](../../data/trade-agreements/records/TA10009.md) | [300018](../../data/customers/records/LIBRAR/300018.md) Thousand Oaks City Library | Institutional | Bronze | 1 yr | 12.60% |
| [TA10010](../../data/trade-agreements/records/TA10010.md) | [300030](../../data/customers/records/LIBRAR/300030.md) Buffalo & Erie County PL | Consortium | — | 3 yr | 25.46% |
| [TA10011](../../data/trade-agreements/records/TA10011.md) | [300031](../../data/customers/records/LIBRAR/300031.md) Rochester PL | Consortium | — | 3 yr | 25.46% |
| [TA10012](../../data/trade-agreements/records/TA10012.md) | [300032](../../data/customers/records/LIBRAR/300032.md) Onondaga County PL | Consortium | — | 3 yr | 25.46% |
| [TA10013](../../data/trade-agreements/records/TA10013.md) | [300033](../../data/customers/records/LIBRAR/300033.md) Queens PL | Consortium | — | 3 yr | 25.46% |
| [TA10014](../../data/trade-agreements/records/TA10014.md) | [300011](../../data/customers/records/BOOKST/300011.md) Consolidated Messenger Books | Bookstore | Gold | 1 yr | 45% |
| [TA10015](../../data/trade-agreements/records/TA10015.md) | [300009](../../data/customers/records/BOOKST/300009.md) Litware Books | Bookstore | Silver | 1 yr | 40% |
| [TA10016](../../data/trade-agreements/records/TA10016.md) | [300010](../../data/customers/records/BOOKST/300010.md) Proseware Bookshop | Bookstore | Silver | 1 yr | 40% |
| [TA10017](../../data/trade-agreements/records/TA10017.md) | [300012](../../data/customers/records/BOOKST/300012.md) Blue Yonder Booksellers | Bookstore | Bronze | 1 yr | 40% |
| [TA10018](../../data/trade-agreements/records/TA10018.md) | [300013](../../data/customers/records/BOOKST/300013.md) Winecoff & Birch Books | Bookstore | Bronze | 1 yr | 40% |
| [TA10019](../../data/trade-agreements/records/TA10019.md) | [300014](../../data/customers/records/DIGPLT/300014.md) Relecloud Digital | Digital Platform | Platinum | 2 yr | 70.90% |
| [TA10020](../../data/trade-agreements/records/TA10020.md) | [300015](../../data/customers/records/DIGPLT/300015.md) Fabrikam eBooks | Digital Platform | Gold | 1 yr | 65.00% |
| [TA10021](../../data/trade-agreements/records/TA10021.md) | [300016](../../data/customers/records/DIGPLT/300016.md) Datum Digital Media | Digital Platform | Platinum | 2 yr | 72.29% |
| [TA10022](../../data/trade-agreements/records/TA10022.md) | [300026](../../data/customers/records/PUBHSE/300026.md) VanArsdel Publishing | Publishing House | Gold | 2 yr | 55.00% |
| [TA10023](../../data/trade-agreements/records/TA10023.md) | [300027](../../data/customers/records/PUBHSE/300027.md) Southridge Media Group | Publishing House | Platinum | 3 yr | 61.20% |
| [TA10024](../../data/trade-agreements/records/TA10024.md) | [300028](../../data/customers/records/PUBHSE/300028.md) Alpine Press International | Publishing House | Silver | 1 yr | 50.00% |
| [TA10025](../../data/trade-agreements/records/TA10025.md) | [300021](../../data/customers/records/PRTSUB/300021.md) Sarah Mitchell | Individual | Bronze | 1 yr | 10.00% |
| [TA10026](../../data/trade-agreements/records/TA10026.md) | [300022](../../data/customers/records/PRTSUB/300022.md) James Rodriguez | Individual | Bronze | 1 yr | 10.00% |
| [TA10027](../../data/trade-agreements/records/TA10027.md) | [300023](../../data/customers/records/PRTSUB/300023.md) Emily Nakamura | Individual | Bronze | 1 yr | 10.00% |
| [TA10028](../../data/trade-agreements/records/TA10028.md) | [300024](../../data/customers/records/PRTSUB/300024.md) Thomas O'Brien | Individual | Silver | 2 yr | 14.50% |
| [TA10029](../../data/trade-agreements/records/TA10029.md) | [300025](../../data/customers/records/PRTSUB/300025.md) Priya Sharma | Individual | Bronze | 1 yr | 23.05% |
| [TA10030](../../data/trade-agreements/records/TA10030.md) | [300006](../../data/customers/records/AUTHOR/300006.md) Marcus Hoffman | Author | Silver | Ongoing | 50.00% |
| [TA10031](../../data/trade-agreements/records/TA10031.md) | [300007](../../data/customers/records/AUTHOR/300007.md) Jennifer Walsh | Author | Bronze | Ongoing | 50.00% |
| [TA10032](../../data/trade-agreements/records/TA10032.md) | [300008](../../data/customers/records/AUTHOR/300008.md) David Chen | Author | Gold | Ongoing | 50.00% |
| [TA10033](../../data/trade-agreements/records/TA10033.md) | [300029](../../data/customers/records/INTERCO/300029.md) Contoso Coffee | Intercompany | Gold | 1 yr | — |

## Related Entities

- [Customer groups](customer-groups.md) — customer group definitions and tier structures
- [Customers](customers.md) — full customer records with engagement attributes
- [Released products](released-products.md) — product catalog with list pricing
- [Sales order origin codes](sales-order-origin-codes.md) — channel pricing rules
- [Cash discounts](cash-discounts.md) — early payment discount codes
- [Payment terms](payment-terms.md) — NET30, NET45, COD, NET15 terms
- [Royalty agreements](royalty-agreements.md) — author royalty schedules (cost side)
