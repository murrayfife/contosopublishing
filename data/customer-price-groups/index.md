# Customer Price Groups

[← Back to Index](../../index.md)

This section defines the customer price groups used for trade agreement pricing in Contoso Publishing (CPUB).

- [Definition](./_definition.md) — structure and rules for customer price group records

## Records

| Price Group | Name |
| ----------- | ---- |
| [INSTPL](records/INSTPL.md) | Institutional — Platinum |
| [INSTGD](records/INSTGD.md) | Institutional — Gold |
| [INSTSV](records/INSTSV.md) | Institutional — Silver |
| [INSTBR](records/INSTBR.md) | Institutional — Bronze |
| [TRDSTD](records/TRDSTD.md) | Bookstore — Standard Trade |
| [TRDPRE](records/TRDPRE.md) | Bookstore — Premium Trade |
| [PLTWHL](records/PLTWHL.md) | Digital Platform — Wholesale |
| [PUBDST](records/PUBDST.md) | Publisher — Distribution |
| [SUBSPR](records/SUBSPR.md) | Individual Subscriber |
| [AUTHPR](records/AUTHPR.md) | Author Pricing |
| [ICXFER](records/ICXFER.md) | Intercompany Transfer |

## Customer Group Mapping

The following table maps customer groups and engagement tiers to their corresponding price group.

| Customer Group | Tier | Price Group |
| -------------- | ---- | ----------- |
| ACADEM | Platinum | [INSTPL](records/INSTPL.md) |
| ACADEM | Gold | [INSTGD](records/INSTGD.md) |
| ACADEM | Silver | [INSTSV](records/INSTSV.md) |
| ACADEM | Bronze | [INSTBR](records/INSTBR.md) |
| LIBRAR | Platinum | [INSTPL](records/INSTPL.md) |
| LIBRAR | Gold | [INSTGD](records/INSTGD.md) |
| LIBRAR | Silver | [INSTSV](records/INSTSV.md) |
| LIBRAR | Bronze | [INSTBR](records/INSTBR.md) |
| BOOKST | Gold | [TRDPRE](records/TRDPRE.md) |
| BOOKST | Silver–Bronze | [TRDSTD](records/TRDSTD.md) |
| DIGPLT | All | [PLTWHL](records/PLTWHL.md) |
| PUBHSE | All | [PUBDST](records/PUBDST.md) |
| PRTSUB | All | [SUBSPR](records/SUBSPR.md) |
| AUTHOR | All | [AUTHPR](records/AUTHPR.md) |
| INTERCO | All | [ICXFER](records/ICXFER.md) |

## Company Configuration

- [Contoso Publishing](../../configs/contoso-publishing/customer-price-groups.md)
