## Definition

Trade agreements define **fixed prices, discounts, and special pricing terms** for customer sales transactions in Contoso Publishing (CPUB). They represent the contractual pricing arrangements between the publisher and its various customer segments — institutions, bookstores, digital platforms, publishing partners, individual subscribers, authors, and intercompany entities.

In Dynamics 365 Finance & Operations, trade agreements are maintained through **Trade agreement journals** under Sales and Marketing > Prices and discounts. Each journal entry specifies the agreement type, customer relation, item relation, pricing, and validity period.

## Agreement Types

| Type | D365 Journal Type | Description |
| ---- | ----------------- | ----------- |
| Sales price | Price (sales) | Fixed unit price for a specific customer/group/item combination |
| Sales line discount | Line discount (sales) | Percentage or amount discount per order line |
| Sales multiline discount | Multiline discount (sales) | Discount based on combined line quantities |
| Sales total discount | Total discount (sales) | Discount based on total invoice amount |

## Structure

Each trade agreement record contains the following properties.

| Property | Description |
| -------- | ----------- |
| Agreement ID | Unique identifier (TA10001–TA10038) |
| Category | Business category: Institutional Subscription, Consortium Cascade, Bookstore Trade Discount, Digital Platform Licensing, Publishing House, Individual Subscription, Author Copies, Intercompany Transfer, or Standard Price List |
| Agreement Type | D365 trade agreement journal type |
| Customer Account | The customer account receiving the pricing |
| Customer Group | Customer group classification |
| Engagement Tier | Customer engagement tier (Platinum, Gold, Silver, Bronze) influencing discount depth |
| Term | Agreement duration: 1 year, 2 year, 3 year, or Ongoing |
| Start / End Date | Validity period |
| Payment Term | Payment terms applicable to the agreement |
| Order Origin | Sales order origin code governing channel pricing rules |
| Effective Discount | Combined effective discount rate after compounding |

Each agreement contains one or more **line sections** specifying pricing per product or product group.

## Scope

Trade agreements are defined at the **company level** within the CPUB (Contoso Publishing) legal entity.

## Pricing Principles

### Discount Stacking Rules

Per the [Sales Order Origin Codes](../sales-order-origin-codes/index.md) configuration:

- **Special pricing and discounts are mutually exclusive** — a single order line receives either a fixed price or a discount, never both.
- **Consortium cascades (CRML channel)** — group-level deals cascade to consortium members; individual side terms do not stack.
- **Promotional overlays (WEB channel)** — suppressed when contract or consortium pricing is active.
- **Renewal loyalty (RNWL channel)** — multi-year prepay earns renewal discount; mid-term additions priced at standard.

### Discount Tiers by Customer Segment

| Customer Group | Engagement Tier | Typical Discount Range |
| -------------- | --------------- | ---------------------- |
| ACADEM | Platinum | 20–25% (volume + multi-year + bundle) |
| ACADEM | Gold | 15–20% (volume + multi-year) |
| ACADEM | Silver | 8–20% (volume or adoption) |
| ACADEM | Bronze | 15% (adoption only) |
| LIBRAR | Platinum | 25% (consortium master) |
| LIBRAR | Gold | 20% (volume + multi-year + bundle) |
| LIBRAR | Silver–Bronze | 8–13% (standard institutional) |
| BOOKST | Gold | 45% (enhanced trade) |
| BOOKST | Silver–Bronze | 40% (standard trade) |
| DIGPLT | Platinum | 70–72% (deep wholesale + volume + term) |
| DIGPLT | Gold | 65% (standard platform wholesale) |
| PUBHSE | Platinum | 61% (strategic distribution partner) |
| PUBHSE | Gold | 55% (standard distribution) |
| PUBHSE | Silver | 50% (selective distribution) |
| PRTSUB | Silver | 15% (subscriber + multi-year) |
| PRTSUB | Bronze | 10% (subscriber only) |
| AUTHOR | All | 50% (own titles) + 100% (review copies) |
| INTERCO | — | Cost + 10% markup |

### Term-Based Pricing

| Term | Multi-Year Discount | Renewal Eligibility |
| ---- | ------------------- | ------------------- |
| 1 year | — | Standard renewal |
| 2 year | 5% | Loyalty renewal bonus |
| 3 year | 5% + price escalation cap (≤ CPI or 3%) | Priority renewal + loyalty bonus |

## Rules

- One trade agreement per customer account per category.
- Agreement IDs follow sequential numbering: TA10001–TA10038.
- Standard price list agreements (TA10034–TA10038) define base list prices for all customers (Account Code = All) by product category. Customer-specific agreements discount from these base prices.
- Consortium member agreements (TA10010–TA10013) inherit pricing from the consortium master (TA10004) and are invoiced centrally.
- Bookstore trade agreements include full returnability within 12 months for unsold print stock.
- Digital platform agreements specify wholesale licensing rates, not retail prices — the platform sets consumer pricing independently.
- Intercompany transfer prices are based on estimated production cost plus a 10% margin.
- All agreements reference the applicable [Sales Order Origin Code](../sales-order-origin-codes/index.md) to determine channel-specific pricing rules.
