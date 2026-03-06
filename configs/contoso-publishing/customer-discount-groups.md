# Customer Discount Groups — Contoso Publishing

[← Back to Contoso Publishing](index.md) · [← Back to Index](../../index.md)

## Source

[Customer discount groups data](../../data/customer-discount-groups/index.md) · [Definition](../../data/customer-discount-groups/_definition.md)

## Overview

Contoso Publishing (CPUB) defines **6 customer discount groups** across three discount types: line discount, multiline discount, and total discount.

### Line Discount Groups

| Group Code | Name |
| ---------- | ---- |
| [INSTLD](../../data/customer-discount-groups/records/INSTLD.md) | Institutional — Line Discount |
| [TRADLD](../../data/customer-discount-groups/records/TRADLD.md) | Bookstore — Trade Line Discount |
| [PLATLD](../../data/customer-discount-groups/records/PLATLD.md) | Digital Platform — Line Discount |
| [PUBDLD](../../data/customer-discount-groups/records/PUBDLD.md) | Publisher — Distribution Line Discount |

### Multiline Discount Group

| Group Code | Name |
| ---------- | ---- |
| [INSTMD](../../data/customer-discount-groups/records/INSTMD.md) | Institutional — Multiline Discount |

### Total Discount Group

| Group Code | Name |
| ---------- | ---- |
| [INSTTD](../../data/customer-discount-groups/records/INSTTD.md) | Institutional — Total Discount |

## Discount Application Flow

```
Sales Order Line
  ├── Line Discount:     Customer discount group (INSTLD/TRADLD/PLATLD/PUBDLD)
  │                      × Line discount group (PRTBKS/EBOOKS/JRNLPR/...)
  │                      = Per-line % discount
  │
  ├── Multiline Discount: Customer discount group (INSTMD)
  │                       × Multiline discount group (JRNALL/TXTALL/PUBCAT/DIGBDL)
  │                       = Combined-line volume discount
  │
  └── Total Discount:    Customer discount group (INSTTD)
                          × Invoice total thresholds (TD10K/TD25K/TD50K)
                          = Invoice-level % discount
```

## Related

- [Trade agreements](trade-agreements.md) — agreements using these discount groups
- [Customer price groups](customer-price-groups.md) — fixed pricing groups
- [Line discount groups](line-discount-groups.md) — item-side line discount classification
- [Multiline discount groups](multiline-discount-groups.md) — item-side multiline discount classification
- [Total discount groups](../../data/total-discount-groups/index.md) — invoice-level discount thresholds
