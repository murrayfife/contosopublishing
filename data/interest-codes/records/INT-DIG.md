# INT-DIG

[← Back to Interest codes summary](../index.md)

| Property        | Value                                                          |
| --------------- | -------------------------------------------------------------- |
| Interest Code   | INT-DIG                                                        |
| Name            | Digital Platform Interest                                      |
| Rate            | 1.5% / month                                                   |
| Basis           | Monthly                                                        |
| Grace Days      | 7                                                              |
| Minimum Amount  | $10.00                                                         |
| Revenue Account | 403100 – Interest fees |

## Description

**INT-DIG** is the interest code for digital platform customers at Contoso Publishing. It charges **1.5% monthly interest** on overdue balances after a **7-day grace period** beyond the invoice due date.

Used with collection letter sequence [SEQ-DIG](../../collection-letter-sequences/records/SEQ-DIG.md) for the **DIGPLT** customer group (Relecloud Digital, Fabrikam eBooks, Datum Digital Media). The shorter grace period reflects the **NET15** payment terms. Interest begins accruing at Level 2 of the dunning sequence (21 days overdue).

The higher minimum charge of **$10.00** reflects the larger transaction volumes typical of digital distribution agreements. Revenue is posted to account **403100 – Interest fees**.
