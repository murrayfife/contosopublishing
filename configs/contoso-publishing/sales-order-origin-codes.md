# Contoso Publishing sales order origin codes

[← Back to Sales Order Origin Codes summary](../../data/sales-order-origin-codes/index.md)

The following sales order origin codes are used by Contoso Publishing (CPUB):

| Origin Code | Order Source | Pricing Characteristics | Discount Characteristics |
| ----------- | ------------ | ----------------------- | ------------------------ |
| [CRMC](../../data/sales-order-origin-codes/records/CRMC.md) | CRM Commercial | Custom pricing for ads & services | Bundled spend discounts |
| [CRML](../../data/sales-order-origin-codes/records/CRML.md) | CRM Library | Journals, eBooks, consortia structures | Consortia cascades; no stacking |
| [DRCT](../../data/sales-order-origin-codes/records/DRCT.md) | Direct (Sales Rep / Account) | Broad portfolio; subs update yearly; tied to stock & contract terms | Volume, multi-year, consortia; special pricing OR discount (not both) |
| [EBKP](../../data/sales-order-origin-codes/records/EBKP.md) | eBook Platform | Same as direct but digital logic | Volume + term-length discounts |
| [EDI](../../data/sales-order-origin-codes/records/EDI.md) | PubEasy / EDI Distributors | Standard print book pricing; delivery timing can shift final price | Negotiated account tiers; depends on fulfillment |
| [LICS](../../data/sales-order-origin-codes/records/LICS.md) | Rights & Permissions Licensing | Rights & permissions pricing | Custom deal based |
| [INSP](../../data/sales-order-origin-codes/records/INSP.md) | Inspection / Sample Orders | Often zero or near-zero price | Not standard |
| [OAPC](../../data/sales-order-origin-codes/records/OAPC.md) | OA / APC Billing | Fixed by article type & publishing model | Rare — usually prepaid fund credits |
| [RNWL](../../data/sales-order-origin-codes/records/RNWL.md) | Renewals Portal | Renewal pricing with loyalty and multi-year incentives | Loyalty + term deals; invoicing can split |
| [SAGN](../../data/sales-order-origin-codes/records/SAGN.md) | Subscription Agents | Optimized journal package pricing | Agent-negotiated, low flexibility |
| [WEB](../../data/sales-order-origin-codes/records/WEB.md) | Ecommerce | Same as Direct with promo overlays | Promos + contract logic (non-stacking) |

### Pricing & discount rules

- **Special pricing vs. discounts are mutually exclusive** — a single order line receives either a special contract price or a discount, never both.
- **Consortia cascades (CRML)** — group-level deals cascade to member institutions, but individual side terms do not stack on top.
- **Promotional overlays (WEB)** — ecommerce promos are suppressed when an existing consortia or contract price is active.
- **Renewal loyalty (RNWL)** — multi-year prepayment earns a renewal discount on the base; mid-term title additions are priced at standard rates.
- **Inspection copies (INSP)** — zero or near-zero pricing; not eligible for standard discounts.
