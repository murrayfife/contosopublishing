# Contoso Publishing — Configuration Archive

A self-contained archive of all Dynamics 365 Finance & Operations configuration and master data for **Contoso Publishing** (legal entity **CPUB**), a publishing division of the Contoso group specializing in coffee-industry books, journals, and digital content.

Archived: 2026-03-06

## Contents

| Folder | Description | Count |
| ------ | ----------- | ----: |
| `configs/contoso-publishing/` | Company configuration profiles | 34 files |
| `data/` | Entity definitions, indexes, and record files | 458 records across 31 entities |
| `docs/` | Contracts, EDI documents, network diagram | 8 files |
| `contoso-royalties/` | Royalty management web application (Node.js) | Full source |
| [index.md](index.md) | Navigable archive index with links to every file | — |

## Business Profile

| Property | Value |
| -------- | ----- |
| Legal Entity | CPUB |
| Address | 2800 Newbury Road, Suite 200, Thousand Oaks, CA 91320, USA |
| Industry | Academic & specialty publishing |
| Revenue streams | Book sales, journal subscriptions, digital content licensing |
| Key cost element | Author royalties |
| Currencies | USD (primary), EUR, GBP, JPY, SEK, BRL, and 10 others |

## Key Entities

| Area | Highlights |
| ---- | ---------- |
| **Products** | 121 released products in the PUBLISH line — books, e-books, textbooks, journals, digital platforms, research publications, professional guides, equipment manuals |
| **Customers** | 37 accounts across 8 groups: academic institutions, authors, bookstores, digital platforms, libraries, print subscribers, publishing houses, intercompany |
| **Vendors** | 38 accounts — 32 authors/royalty payees (AUTHRS) and 6 broker agents (BRKAGT) |
| **Royalties** | 42 royalty agreements linking authors to titles |
| **Trade agreements** | 33 customer-specific pricing tiers (Platinum/Gold/Silver/Bronze) |
| **Sales orders** | 30 orders totaling $433,380 across 11 origin channels |
| **Broker contracts** | 6 distribution broker partnerships |

## How to Browse

Start at [index.md](index.md) — it links to every configuration file and data entity. From there:

- **Configuration → Data**: Each config file links customer accounts and product items directly to their data records (e.g., clicking `300001` in customers.md opens the full Woodgrove University record).
- **Data → Data**: Record files cross-reference related entities (e.g., a vendor record links to its vendor group; a customer links to its customer group and payment terms).
- **Data → Configuration**: Each entity index links back to the Contoso Publishing config that references it.

All 3,679 internal links are verified to resolve within this archive.

## Filtering

This archive contains only data records referenced by Contoso Publishing configuration files. Records belonging exclusively to other companies (e.g., Contoso Coffee) have been removed.

**Included:**
- PUBLISH product line only (8 Contoso Coffee product lines excluded)
- CPUB customer groups: ACADEM, AUTHOR, BOOKST, DIGPLT, LIBRAR, PRTSUB, PUBHSE, INTERCO
- CPUB vendor groups: AUTHRS, BRKAGT
- Shared entities (payment terms, currency codes, etc.) limited to the subset used by CPUB

**Retained for context:**
- Entity `_definition.md` files (D365 form references, field structures, business rules)
- Entity `index.md` files (filtered to only list records present in the archive)

## File Format

All data is stored as UTF-8 Markdown following a consistent structure:

- **Record files**: H1 heading (primary key), property table, description, and entity-specific sections
- **Definition files**: Entity definition, D365 form reference, field structure, scope, business rules
- **Config files**: Company-level settings with linked references to data records
- **Index files**: Summary tables with links to all records in the entity

This archive is compatible with Obsidian, VS Code markdown preview, and any standard markdown renderer.
