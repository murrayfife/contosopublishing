# Contoso Publishing interest codes

[← Back to Interest codes summary](../../data/interest-codes/index.md)

The following interest codes are used by Contoso Publishing (CPUB):

| Interest Code | Name | Rate | Grace Days | Min. Amount | Revenue Account |
| ------------- | ---- | ---- | ---------- | ----------- | --------------- |
| [INT-STD](../../data/interest-codes/records/INT-STD.md) | Standard Interest | 1.5% / month | 15 | $5.00 | 403100 |
| [INT-DIG](../../data/interest-codes/records/INT-DIG.md) | Digital Platform Interest | 1.5% / month | 7 | $10.00 | 403100 |

### Interest code descriptions

- **INT-STD** — Standard monthly interest for institutional and business customers. 15-day grace period after invoice due date. Used with SEQ-INST (beginning at Level 3).
- **INT-DIG** — Monthly interest for digital platform customers. Shorter 7-day grace period aligned with NET15 terms. Used with SEQ-DIG (beginning at Level 2).

Interest revenue posts to **403100 – Interest fees**. Collection fees post to **403120 – Collection fees**.
