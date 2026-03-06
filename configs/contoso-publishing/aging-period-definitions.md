# Contoso Publishing aging period definitions

[← Back to Aging period definitions summary](../../data/aging-period-definitions/index.md)

The following aging period definitions are used by Contoso Publishing (CPUB):

| Definition | Name | Periods | Used By |
| ---------- | ---- | ------- | ------- |
| [CPUB-STD](../../data/aging-period-definitions/records/CPUB-STD.md) | Standard Aging | Current, 1–30, 31–60, 61–90, 91–120, 121+ | ACADEM, BOOKST, LIBRAR, PUBHSE, DIGPLT, AUTHOR, INTERCO |
| [CPUB-SUB](../../data/aging-period-definitions/records/CPUB-SUB.md) | Subscriber Aging | Current, 1–15, 16–30, 31–45, 46–60, 61+ | PRTSUB |

### Definition descriptions

- **CPUB-STD** — Standard aging with 30-day buckets aligned with NET30 payment terms. Used for all institutional, business, and partner customer groups.
- **CPUB-SUB** — Compressed aging with 15-day buckets for COD-based print subscribers. Enables faster identification of lapsed subscriptions.
