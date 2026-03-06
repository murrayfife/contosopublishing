# INT-STD

[← Back to Interest codes summary](../index.md)

| Property        | Value                                                          |
| --------------- | -------------------------------------------------------------- |
| Interest Code   | INT-STD                                                        |
| Name            | Standard Interest                                              |
| Rate            | 1.5% / month                                                   |
| Basis           | Monthly                                                        |
| Grace Days      | 15                                                             |
| Minimum Amount  | $5.00                                                          |
| Revenue Account | 403100 – Interest fees |

## Description

**INT-STD** is the standard interest code for Contoso Publishing. It charges **1.5% monthly interest** on overdue balances after a **15-day grace period** beyond the invoice due date.

Used with collection letter sequence [SEQ-INST](../../collection-letter-sequences/records/SEQ-INST.md) for institutional and business customer groups (ACADEM, BOOKST, LIBRAR, PUBHSE). Interest begins accruing at Level 3 of the dunning sequence (75 days overdue).

The minimum charge of **$5.00** ensures that small outstanding balances still generate a meaningful interest charge. Revenue is posted to account **403100 – Interest fees**.
