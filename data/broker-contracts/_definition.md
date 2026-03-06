## Definition

Broker contracts define the contractual terms under which **broker commission payments** are calculated and settled for external sales channel intermediaries. Each contract links a broker vendor to the product categories they help distribute, specifying the commission calculation basis, rates, volume tiers, and payment terms.

In Dynamics 365, broker contracts are configured using the **Vendor rebates and royalties** module under Procurement. The agreement type is set to "Vendor Rebate" to distinguish from author royalty agreements (which use "Vendor Royalty"). Both types share the same MCRRoyaltyTable form but differ in accrual behavior and financial posting.

## D365 Form Reference

| Property | Value |
| -------- | ----- |
| Menu item | `MCRRoyaltyTable` (Display) |
| Form name | `MCRRoyaltyTable` |
| Caption | Royalty agreements |
| Navigation | Procurement and sourcing > Vendor rebates and royalties > Royalty agreements |
| URL | [https://mufifedemo46.operations.dynamics.com/?mi=MCRRoyaltyTable&cmp=CPUB](https://mufifedemo46.operations.dynamics.com/?mi=MCRRoyaltyTable&cmp=CPUB) |
| Filter | Agreement Type = "Vendor Rebate" |

## Structure

Each broker contract record contains the following header properties.

| Property | Description |
| -------- | ----------- |
| Contract ID | Unique identifier for the broker contract (BC prefix) |
| Vendor Account | The broker vendor account from the [BRKAGT](../vendor-groups/records/BRKAGT.md) vendor group |
| Vendor Name | Broker firm display name |
| Agreement Type | Always "Vendor Rebate" |
| Currency | Settlement currency (matches vendor currency) |
| Payment Term | Commission payment frequency — typically [NET30](../payment-terms/records/NET30.md) or [NET15](../payment-terms/records/NET15.md) |
| Cumulation | Calculation period for commission accruals (Monthly, Quarterly, or Annual) |
| Status | Active or Draft |
| Start Date | Contract effective date |
| End Date | Contract expiration date |
| Sales Channel | The sales order origin code aligned with this broker's channel |

Each contract contains one or more **lines** specifying commission terms per product category.

### Print Book Commission Lines

| Property | Description |
| -------- | ----------- |
| Product Scope | Print book titles or categories covered |
| Commission Item | [BRK10010](../released-products/records/PUBLISH/BRK/BRK10010.md) (Print Book Broker Commission) |
| Basis | Calculation method — "% of net sales" or "% of wholesale revenue" |
| Rate | Percentage of revenue owed to the broker |
| Volume Tiers | Optional tiered rates based on cumulative revenue thresholds |

### E-Book Commission Lines

| Property | Description |
| -------- | ----------- |
| Product Scope | E-book and digital edition titles covered |
| Commission Item | [BRK10020](../released-products/records/PUBLISH/BRK/BRK10020.md) (E-Book Broker Commission) |
| Basis | "% of net sales" or "% of digital revenue" |
| Rate | Percentage of digital sales revenue owed to the broker |

### Journal Subscription Commission Lines

| Property | Description |
| -------- | ----------- |
| Product Scope | Journal subscriptions and institutional access packages |
| Commission Item | [BRK10030](../released-products/records/PUBLISH/BRK/BRK10030.md) (Journal Subscription Broker Commission) |
| Basis | "% of subscription revenue" |
| Rate | Percentage of subscription revenue owed to the broker |

### Rights & Licensing Commission Lines

| Property | Description |
| -------- | ----------- |
| Product Scope | Translation rights, territorial licenses, permissions |
| Commission Item | [BRK10040](../released-products/records/PUBLISH/BRK/BRK10040.md) (Rights & Licensing Broker Commission) |
| Basis | "% of licensing revenue" |
| Rate | Percentage of licensing deal revenue owed to the broker |

## Scope

Broker contracts are defined at the **company level** within the CPUB (Contoso Publishing) legal entity.

## Commission Rate Schedule

### Subscription Agents (Journal Subscriptions)

| Cumulative Annual Revenue | Rate |
| ------------------------- | ---- |
| All volumes | 5% of subscription revenue |

### Book Wholesalers / Distributors (Print Books)

| Cumulative Annual Revenue | Rate |
| ------------------------- | ---- |
| $0 – $500,000 | 15% of wholesale revenue |
| $500,001 – $1,000,000 | 18% of wholesale revenue |
| Over $1,000,000 | 20% of wholesale revenue |

### Rights & Licensing Agents

| Deal Type | Rate |
| --------- | ---- |
| Standard single-territory rights | 10% of licensing revenue |
| Multi-territory / complex deals | 15% of licensing revenue |

### Digital Distribution Partners (E-Books)

| Cumulative Annual Revenue | Rate |
| ------------------------- | ---- |
| All volumes | 12% of digital sales revenue |

### Academic Sales Representatives

| Product Type | Rate |
| ------------ | ---- |
| Print book adoptions | 8% of net sales |
| E-book adoptions | 8% of net sales |

### Library Consortium Brokers

| Product Type | Rate |
| ------------ | ---- |
| Journal consortium packages | 6% of consortium revenue |
| Digital content collections | 6% of consortium revenue |

## Financial Posting

| Account | Name | Purpose |
| ------- | ---- | ------- |
| 602150 | Commission expense | Broker commission cost recognition |
| 211500 | Commissions payable | Accrued broker commission liability |
| 131400 | Prepaid Commissions | Advance payments to brokers (if applicable) |
| 130610 | Accrued Vendor Rebates Receivable | Rebate receivable offset (system-generated) |

## Rules

- One contract per broker vendor, covering all product categories that broker handles.
- Broker contracts use Agreement Type "Vendor Rebate" — not "Vendor Royalty" (which is reserved for author royalties).
- The `Sales Channel` field aligns each contract to the appropriate sales order origin code (SAGN, EDI, LICS, EBKP, DRCT, CRML) for filtering and reporting.
- Commission accruals are posted when sales orders invoiced through the broker's channel are matched to the contract.
- The default cumulation period is **Quarterly** for most brokers. High-volume distributors (annual revenue > $1M) use **Monthly** cumulation.
- Volume-tiered rates are recalculated at each cumulation period boundary based on cumulative year-to-date revenue.
- All contracts run from 2026-01-01 to 2028-12-31 (3-year term), matching the royalty agreement term.
- Commissions are non-recoverable — if a sales order is credited or returned, the commission accrual is reversed proportionally.
- Commission items (BRK series) use the [ROYALT](../item-groups/records/ROYALT.md) item group and [EXP](../item-model-groups/records/EXP.md) model group (non-stocked, expensed), following the same pattern as author royalty items (ROY series).
