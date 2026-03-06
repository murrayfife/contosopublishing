# Multiline Discount Groups — Contoso Publishing

[← Back to Contoso Publishing](index.md) · [← Back to Index](../../index.md)

## Source

[Multiline discount groups data](../../data/multiline-discount-groups/index.md) · [Definition](../../data/multiline-discount-groups/_definition.md)

## Overview

Contoso Publishing (CPUB) defines **4 multiline discount groups** to aggregate quantities across multiple order lines for volume-based discount tiers.

## Groups

| Price Group | Name |
| ----------- | ---- |
| [JRNALL](../../data/multiline-discount-groups/records/JRNALL.md) | All Journals Bundle |
| [TXTALL](../../data/multiline-discount-groups/records/TXTALL.md) | All Textbooks Bundle |
| [PUBCAT](../../data/multiline-discount-groups/records/PUBCAT.md) | Full Catalog Bundle |
| [DIGBDL](../../data/multiline-discount-groups/records/DIGBDL.md) | Digital Bundle |

## Volume Tier Thresholds

| Multiline Group | 3+ Lines | 6+ Lines | 10+ Lines |
| --------------- | -------- | -------- | --------- |
| JRNALL | 5% additional | 8% additional | 10% additional |
| TXTALL | 3% additional | 5% additional | — |
| PUBCAT | — | — | 3% additional |
| DIGBDL | 3% additional | 5% additional | 8% additional |

## Related

- [Trade agreements](trade-agreements.md) — agreements leveraging multiline discounts
- [Line discount groups](line-discount-groups.md) — per-line item discount groups
- [Customer discount groups](customer-discount-groups.md) — customer dimension for discount agreements
