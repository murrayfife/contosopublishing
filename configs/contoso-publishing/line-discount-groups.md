# Line Discount Groups — Contoso Publishing

[← Back to Contoso Publishing](index.md) · [← Back to Index](../../index.md)

## Source

[Line discount groups data](../../data/line-discount-groups/index.md) · [Definition](../../data/line-discount-groups/_definition.md)

## Overview

Contoso Publishing (CPUB) defines **9 line discount groups** to classify published products for trade agreement line discounts. Each group corresponds to a product category in the publishing catalog and determines which percentage discounts apply per sales order line.

## Groups

| Price Group | Name |
| ----------- | ---- |
| [PRTBKS](../../data/line-discount-groups/records/PRTBKS.md) | Print Books |
| [EBOOKS](../../data/line-discount-groups/records/EBOOKS.md) | E-Books & Digital Editions |
| [JRNLPR](../../data/line-discount-groups/records/JRNLPR.md) | Journals — Print |
| [JRNLDG](../../data/line-discount-groups/records/JRNLDG.md) | Journals — Digital |
| [TXTBKS](../../data/line-discount-groups/records/TXTBKS.md) | Textbooks |
| [DIGPRD](../../data/line-discount-groups/records/DIGPRD.md) | Digital Products & Platforms |
| [EQPMAN](../../data/line-discount-groups/records/EQPMAN.md) | Equipment Manuals |
| [PROFCR](../../data/line-discount-groups/records/PROFCR.md) | Professional & Certification |
| [RESMTH](../../data/line-discount-groups/records/RESMTH.md) | Research Methods |

## Product Category Mapping

| Line Discount Group | Released Product Prefixes | Format |
| ------------------- | ------------------------- | ------ |
| PRTBKS | PUB10*, PUB11* (even-digit) | Print books |
| EBOOKS | PUB*11/21/31/41/51/61, TXT*11, RES*11, PRO*11 | E-books & digital |
| JRNLPR | JRN*10 | Print journals |
| JRNLDG | JRN*11 | Digital journals |
| TXTBKS | TXT* (all) | Textbooks |
| DIGPRD | DIG* | Digital platforms & licenses |
| EQPMAN | PUB20* | Equipment manuals |
| PROFCR | PRO* | Professional & certification |
| RESMTH | RES* | Research methods |

## Related

- [Trade agreements](trade-agreements.md) — agreements that reference these groups
- [Released products](released-products.md) — product catalog with group assignments
- [Customer discount groups](customer-discount-groups.md) — customer dimension for discount agreements
