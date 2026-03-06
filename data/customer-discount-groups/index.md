# Customer Discount Groups

[← Back to Index](../../index.md)

This section defines the customer discount groups used for discount-type trade agreements in Contoso Publishing (CPUB).

- [Definition](./_definition.md) — structure and rules for customer discount group records

## Records

| Group Code | Name | Discount Type |
| ---------- | ---- | ------------- |
| [INSTLD](records/INSTLD.md) | Institutional — Line Discount | Line discount |
| [TRADLD](records/TRADLD.md) | Bookstore — Trade Line Discount | Line discount |
| [PLATLD](records/PLATLD.md) | Digital Platform — Line Discount | Line discount |
| [PUBDLD](records/PUBDLD.md) | Publisher — Distribution Line Discount | Line discount |
| [INSTMD](records/INSTMD.md) | Institutional — Multiline Discount | Multiline discount |
| [INSTTD](records/INSTTD.md) | Institutional — Total Discount | Total discount |

## Discount Type Reference

### Line Discount Groups

These groups pair with [Line Discount Groups](../line-discount-groups/index.md) (item dimension) to define per-line discount rates.

| Group Code | Customer Segments | Typical Discount |
| ---------- | ----------------- | ---------------- |
| [INSTLD](records/INSTLD.md) | ACADEM, LIBRAR | 5–15% by tier |
| [TRADLD](records/TRADLD.md) | BOOKST | 40–45% trade |
| [PLATLD](records/PLATLD.md) | DIGPLT | 65–72% wholesale |
| [PUBDLD](records/PUBDLD.md) | PUBHSE | 50–61% distribution |

### Multiline Discount Groups

These groups pair with [Multiline Discount Groups](../multiline-discount-groups/index.md) (item dimension) to define combined-line volume discounts.

| Group Code | Customer Segments | Trigger |
| ---------- | ----------------- | ------- |
| [INSTMD](records/INSTMD.md) | ACADEM, LIBRAR | Multi-product adoption across catalog |

### Total Discount Groups

These groups apply at the invoice total level — no item dimension needed.

| Group Code | Customer Segments | Trigger |
| ---------- | ----------------- | ------- |
| [INSTTD](records/INSTTD.md) | ACADEM, LIBRAR (high-volume) | Order total > $10K |

## Company Configuration

- [Contoso Publishing](../../configs/contoso-publishing/customer-discount-groups.md)
