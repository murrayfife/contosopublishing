# Contoso Publishing — Archive

This archive contains the configuration and associated data for the **Contoso Publishing** company profile (D365 legal entity: **CPUB**). Data records are filtered to include only those referenced by Contoso Publishing configuration files.

Archived: 2026-03-06

---

## Archive Structure

```
archive/contoso-publishing/
├── configs/contoso-publishing/   # Company configuration profiles (34 files)
├── data/                         # Entity data — definitions, indexes, records (458 records)
│                                 # Filtered to CPUB-referenced records only
├── docs/                         # Supporting documents (8 files)
├── contoso-royalties/            # Royalty management web application
└── index.md                      # This file
```

---

## Configuration Files

Source: `configs/contoso-publishing/`

| Configuration | File |
| ------------- | ---- |
| Aging Period Definitions | [aging-period-definitions.md](configs/contoso-publishing/aging-period-definitions.md) |
| Bank Accounts | [bank-accounts.md](configs/contoso-publishing/bank-accounts.md) |
| Broker Contracts | [broker-contracts.md](configs/contoso-publishing/broker-contracts.md) |
| Buyer Groups | [buyer-groups.md](configs/contoso-publishing/buyer-groups.md) |
| Cash Discounts | [cash-discounts.md](configs/contoso-publishing/cash-discounts.md) |
| Collection Letter Sequences | [collection-letter-sequences.md](configs/contoso-publishing/collection-letter-sequences.md) |
| Commission Groups | [commission-groups.md](configs/contoso-publishing/commission-groups.md) |
| Currency Codes | [currency-codes.md](configs/contoso-publishing/currency-codes.md) |
| Customer Attributes | [customer-attributes.md](configs/contoso-publishing/customer-attributes.md) |
| Customer Discount Groups | [customer-discount-groups.md](configs/contoso-publishing/customer-discount-groups.md) |
| Customer Groups | [customer-groups.md](configs/contoso-publishing/customer-groups.md) |
| Customer Pools | [customer-pools.md](configs/contoso-publishing/customer-pools.md) |
| Customer Price Groups | [customer-price-groups.md](configs/contoso-publishing/customer-price-groups.md) |
| Customers | [customers.md](configs/contoso-publishing/customers.md) |
| Interest Codes | [interest-codes.md](configs/contoso-publishing/interest-codes.md) |
| Item Groups | [item-groups.md](configs/contoso-publishing/item-groups.md) |
| Item Model Groups | [item-model-groups.md](configs/contoso-publishing/item-model-groups.md) |
| Journal Names | [journal-names.md](configs/contoso-publishing/journal-names.md) |
| Ledger Accounts | [ledger-accounts.md](configs/contoso-publishing/ledger-accounts.md) |
| Lifecycle States | [lifecycle-states.md](configs/contoso-publishing/lifecycle-states.md) |
| Line Discount Groups | [line-discount-groups.md](configs/contoso-publishing/line-discount-groups.md) |
| Multiline Discount Groups | [multiline-discount-groups.md](configs/contoso-publishing/multiline-discount-groups.md) |
| Payment Terms | [payment-terms.md](configs/contoso-publishing/payment-terms.md) |
| Product Bundles | [product-bundles.md](configs/contoso-publishing/product-bundles.md) |
| Released Products | [released-products.md](configs/contoso-publishing/released-products.md) |
| Royalty Agreements | [royalty-agreements.md](configs/contoso-publishing/royalty-agreements.md) |
| Sales Order Origin Codes | [sales-order-origin-codes.md](configs/contoso-publishing/sales-order-origin-codes.md) |
| Sales Orders | [sales-orders.md](configs/contoso-publishing/sales-orders.md) |
| Total Discount Groups | [total-discount-groups.md](configs/contoso-publishing/total-discount-groups.md) |
| Trade Agreements | [trade-agreements.md](configs/contoso-publishing/trade-agreements.md) |
| Units of Measure | [units-of-measure.md](configs/contoso-publishing/units-of-measure.md) |
| Vendor Groups | [vendor-groups.md](configs/contoso-publishing/vendor-groups.md) |
| Vendors | [vendors.md](configs/contoso-publishing/vendors.md) |

---

## Data Entity Folders

Source: `data/`

| Entity | Records |
| ------ | ------: |
| [aging-period-definitions](data/aging-period-definitions/index.md) | 2 |
| [bank-accounts](data/bank-accounts/index.md) | 1 |
| [broker-contracts](data/broker-contracts/index.md) | 6 |
| [buyer-groups](data/buyer-groups/index.md) | 5 |
| [cash-discounts](data/cash-discounts/index.md) | 0 |
| [collection-letter-sequences](data/collection-letter-sequences/index.md) | 4 |
| [commission-groups](data/commission-groups/index.md) | 4 |
| [currency-codes](data/currency-codes/index.md) | 5 |
| [customer-discount-groups](data/customer-discount-groups/index.md) | 6 |
| [customer-groups](data/customer-groups/index.md) | 8 |
| [customer-pools](data/customer-pools/index.md) | 6 |
| [customer-price-groups](data/customer-price-groups/index.md) | 11 |
| [customers](data/customers/index.md) | 37 |
| [interest-codes](data/interest-codes/index.md) | 2 |
| [item-groups](data/item-groups/index.md) | 9 |
| [item-model-groups](data/item-model-groups/index.md) | 3 |
| [journal-names](data/journal-names/index.md) | 28 |
| [lifecycle-states](data/lifecycle-states/index.md) | 6 |
| [line-discount-groups](data/line-discount-groups/index.md) | 9 |
| [multiline-discount-groups](data/multiline-discount-groups/index.md) | 4 |
| [payment-terms](data/payment-terms/index.md) | 8 |
| [product-bundles](data/product-bundles/index.md) | 1 |
| [released-products](data/released-products/index.md) | 121 |
| [royalty-agreements](data/royalty-agreements/index.md) | 42 |
| [sales-order-origin-codes](data/sales-order-origin-codes/index.md) | 11 |
| [sales-orders](data/sales-orders/index.md) | 30 |
| [total-discount-groups](data/total-discount-groups/index.md) | 3 |
| [trade-agreements](data/trade-agreements/index.md) | 33 |
| [units-of-measure](data/units-of-measure/index.md) | 3 |
| [vendor-groups](data/vendor-groups/index.md) | 12 |
| [vendors](data/vendors/index.md) | 38 |

---

## Supporting Documents

Source: `docs/`

| Document | Description |
| -------- | ----------- |
| [publishing-network.html](docs/publishing-network.html) | Interactive publishing network visualization |
| [contracts/royalty-management-app-spec.md](docs/contracts/royalty-management-app-spec.md) | Royalty management application specification |
| [contracts/royalty-management-app-build.md](docs/contracts/royalty-management-app-build.md) | Royalty management application build notes |
| [contracts/NYCCLD-subscription-agreement.md](docs/contracts/NYCCLD-subscription-agreement.md) | NYC Library District subscription agreement |
| [contracts/EDI/](docs/contracts/EDI/) | EDI 850 purchase order documents (4 files) |

---

## Royalty Management Application

Source: `contoso-royalties/`

The royalty management web application (Node.js) used for processing and tracking royalty agreements. Includes source code, database migrations, and documentation.

---

## Notes

- **Ledger Accounts** and **Customer Attributes** config files are self-contained (no corresponding `data/` folder).
- **Cash Discounts** has no company-specific records (Contoso Publishing uses default/shared discounts only).
- Data records are filtered to only include those explicitly referenced by Contoso Publishing configuration files. Shared entities (e.g., `currency-codes`, `customer-groups`) include only the subset used by CPUB.
- Entity data folders retain `_definition.md` and `index.md` for context; only unreferenced record files were removed.
- Released products include only the **PUBLISH** product line. Contoso Coffee product lines (ACC, CCORE, CMP, COFBEAN, FOODBV, MACHINE, PKG, ZCORE) are excluded.
- Customer and vendor records include only CPUB-specific groups (ACADEM, AUTHOR, BOOKST, DIGPLT, LIBRAR, PRTSUB, PUBHSE, INTERCO for customers; AUTHRS, BRKAGT for vendors).
