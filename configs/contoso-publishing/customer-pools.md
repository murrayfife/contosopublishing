# Contoso Publishing customer pools

[← Back to Customer pools summary](../../data/customer-pools/index.md)

The following customer pools are used by Contoso Publishing (CPUB) in the collections workspace:

| Pool ID | Name | Filter | Description |
| ------- | ---- | ------ | ----------- |
| [CPUB-INST](../../data/customer-pools/records/CPUB-INST.md) | Institutional AR | Groups: ACADEM, LIBRAR | Universities and libraries |
| [CPUB-RETAIL](../../data/customer-pools/records/CPUB-RETAIL.md) | Retail & Bookstore AR | Group: BOOKST | Bookstore and retail accounts |
| [CPUB-DIGITAL](../../data/customer-pools/records/CPUB-DIGITAL.md) | Digital Platform AR | Group: DIGPLT | Digital distribution partners |
| [CPUB-PUBHSE](../../data/customer-pools/records/CPUB-PUBHSE.md) | Publishing Partners AR | Group: PUBHSE | Co-publishing and distribution partners |
| [CPUB-SUBS](../../data/customer-pools/records/CPUB-SUBS.md) | Subscriber AR | Group: PRTSUB | Individual print subscribers |
| [CPUB-OVERDUE](../../data/customer-pools/records/CPUB-OVERDUE.md) | All Overdue 90+ | Balance aging > 90 days | Cross-group escalation pool for AR manager review |

### Pool descriptions

- **CPUB-INST** — Combines academic and library accounts. High-value customers with slow but reliable payment cycles.
- **CPUB-RETAIL** — Bookstore accounts requiring regular follow-up on trade credit.
- **CPUB-DIGITAL** — Digital distribution partners on NET15 terms with content suspension leverage.
- **CPUB-PUBHSE** — Publishing house partners for co-publishing and distribution agreements.
- **CPUB-SUBS** — Individual print subscribers on COD terms; subscription suspension is the primary lever.
- **CPUB-OVERDUE** — Cross-cutting escalation pool capturing all accounts over 90 days past due (excludes INTERCO).
