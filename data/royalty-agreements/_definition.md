## Definition

Royalty agreements define the contractual terms under which **author royalty payments** are calculated and settled. Each agreement links a vendor (author) to the products they have authored, specifying the royalty calculation basis, rates, and payment frequency.

In Dynamics 365, royalty agreements are configured using the **Vendor rebates and royalties** module under Procurement. The agreement type is set to "Vendor Royalty" to distinguish from volume-based vendor rebates.

## D365 Form Reference

| Property | Value |
| -------- | ----- |
| Menu item | `MCRRoyaltyTable` (Display) |
| Form name | `MCRRoyaltyTable` |
| Caption | Royalty agreements |
| Navigation | Procurement and sourcing > Vendor rebates and royalties > Royalty agreements |
| URL | [https://mufifedemo46.operations.dynamics.com/?mi=MCRRoyaltyTable&cmp=CPUB](https://mufifedemo46.operations.dynamics.com/?mi=MCRRoyaltyTable&cmp=CPUB) |

## Structure

Each royalty agreement record contains the following header properties.

| Property | Description |
| -------- | ----------- |
| Agreement ID | Unique identifier for the royalty agreement |
| Vendor Account | The author vendor account from the [AUTHRS](../vendor-groups/records/AUTHRS.md) vendor group |
| Vendor Name | Author display name |
| Agreement Type | Always "Vendor Royalty" |
| Currency | Settlement currency (matches vendor currency) |
| Payment Term | Royalty payment frequency — [RTLYQ](../payment-terms/records/RTLYQ.md) (quarterly), [RTLYM](../payment-terms/records/RTLYM.md) (monthly), or [RTLYA](../payment-terms/records/RTLYA.md) (on acceptance) |
| Cumulation | Calculation period for royalty accruals |
| Status | Active or Draft |
| Start Date | Agreement effective date |
| End Date | Agreement expiration date |

Each agreement contains one or more **lines** specifying royalty terms per product.

### Book & E-Book Royalty Lines

| Property | Description |
| -------- | ----------- |
| Item | The released product (book/e-book) |
| Royalty Item | [ROY10010](../released-products/records/PUBLISH/ROY/ROY10010.md) (print) or [ROY10020](../released-products/records/PUBLISH/ROY/ROY10020.md) (e-book) |
| Role | Sole author, Lead author, or Contributing author |
| Basis | Calculation method — "% of net sales" for all book royalties |
| Rate | Percentage of net sales revenue owed to the author |

### Journal Royalty Lines

| Property | Description |
| -------- | ----------- |
| Journal | The journal publication |
| Role | Editor-in-Chief or Editorial board member |
| Royalty Item | [ROY11010](../released-products/records/PUBLISH/ROY/ROY11010.md) (Journal Article Royalty) |
| Basis | "Annual stipend" for Editors-in-Chief, "Per review" for board members |
| Amount | Fixed payment amount |

## Scope

Royalty agreements are defined at the **company level** within the CPUB (Contoso Publishing) legal entity.

## Royalty Rate Schedule

### Print Books (ROY10010)

| Author Role | Rate |
| ----------- | ---- |
| Sole author | 15% of net sales |
| Lead author | 12% of net sales |
| Contributing author | 8% of net sales |

### E-Books (ROY10020)

| Author Role | Rate |
| ----------- | ---- |
| Sole author | 25% of net sales |
| Lead author | 20% of net sales |
| Contributing author | 15% of net sales |

### Equipment Manuals (PUB20xxx)

| Author Role | Print Rate | Digital Rate |
| ----------- | ---------- | ------------ |
| Sole author | 10% | 18% |
| Lead author | 8% | 14% |
| Contributing author | 5% | 10% |

### Journal Editorial (ROY11010)

| Role | Basis | Amount |
| ---- | ----- | ------ |
| Editor-in-Chief | Annual stipend | $4,000 per journal |
| Editorial board member | Per review | $350 per review |

## Rules

- One agreement per author vendor, covering all their authored products and journal roles.
- The first-listed author in product metadata is the **lead author**; others are **contributing authors**.
- Royalties are accrued against the [ROYALT](../item-groups/records/ROYALT.md) item group using the [EXP](../item-model-groups/records/EXP.md) model group (non-stocked, expensed).
- The default payment term is [RTLYQ](../payment-terms/records/RTLYQ.md) (quarterly). High-volume authors with 10+ product lines or multiple Editor-in-Chief roles use [RTLYM](../payment-terms/records/RTLYM.md) (monthly).
- Equipment manual royalty rates are lower than trade book rates, reflecting the technical / limited-audience nature of these publications.
- E-book royalty rates are higher than print rates due to lower production and distribution costs.
- All agreements run from 2026-01-01 to 2028-12-31 (3-year term).
