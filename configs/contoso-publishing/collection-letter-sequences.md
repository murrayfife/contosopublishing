# Contoso Publishing collection letter sequences

[← Back to Collection letter sequences summary](../../data/collection-letter-sequences/index.md)

The following collection letter sequences are used by Contoso Publishing (CPUB):

| Sequence | Name | Levels | Customer Groups |
| -------- | ---- | ------ | --------------- |
| [SEQ-INST](../../data/collection-letter-sequences/records/SEQ-INST.md) | Institutional / Business | 4 | ACADEM, BOOKST, LIBRAR, PUBHSE |
| [SEQ-DIG](../../data/collection-letter-sequences/records/SEQ-DIG.md) | Digital Platforms | 4 | DIGPLT |
| [SEQ-SUB](../../data/collection-letter-sequences/records/SEQ-SUB.md) | Print Subscribers | 3 | PRTSUB |
| [SEQ-AUTH](../../data/collection-letter-sequences/records/SEQ-AUTH.md) | Authors | 2 | AUTHOR |

### Sequence descriptions

- **SEQ-INST** — Graduated 4-level sequence (15→45→75→105 days). Fees and interest begin at Level 3. Used for institutional and business customers with longer AP cycles.
- **SEQ-DIG** — Accelerated 4-level sequence (7→21→35→50 days). Interest begins at Level 2; content suspension at Level 4. Aligned with NET15 digital platform terms.
- **SEQ-SUB** — 3-level sequence (7→21→35 days). No fees or interest — subscription suspension is the enforcement mechanism.
- **SEQ-AUTH** — 2-level sequence (30→60 days). No fees or interest — outstanding balances may be offset against future royalty payments.

### Customer group assignments

| Customer Group | Payment Terms | Collection Letter Seq | Interest Code | Aging Definition |
| -------------- | ------------- | --------------------- | ------------- | ---------------- |
| ACADEM | NET30 | SEQ-INST | INT-STD | CPUB-STD |
| BOOKST | NET30 | SEQ-INST | INT-STD | CPUB-STD |
| LIBRAR | NET30 | SEQ-INST | INT-STD | CPUB-STD |
| PUBHSE | NET30 | SEQ-INST | INT-STD | CPUB-STD |
| DIGPLT | NET15 | SEQ-DIG | INT-DIG | CPUB-STD |
| PRTSUB | COD | SEQ-SUB | *(none)* | CPUB-SUB |
| AUTHOR | NET30 | SEQ-AUTH | *(none)* | CPUB-STD |
| INTERCO | NET30 | *(none)* | *(none)* | CPUB-STD |
