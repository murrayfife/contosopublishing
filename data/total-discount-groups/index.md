# Total Discount Groups

[← Back to Index](../../index.md)

This section defines the total discount threshold tiers for invoice-level discounts in Contoso Publishing (CPUB).

- [Definition](./_definition.md) — structure and rules for total discount group records

## Records

| Threshold Code | Name | Discount Rate | Minimum Amount |
| -------------- | ---- | ------------- | -------------- |
| [TD10K](records/TD10K.md) | Total Discount — $10K Threshold | 2% | $10,000.00 |
| [TD25K](records/TD25K.md) | Total Discount — $25K Threshold | 3% | $25,000.00 |
| [TD50K](records/TD50K.md) | Total Discount — $50K Threshold | 5% | $50,000.00 |

## Tier Escalation

Total discounts apply the **highest qualifying tier** based on the invoice total after line and multiline discounts:

```
Invoice ≥ $10,000  →  2% total discount (TD10K)
Invoice ≥ $25,000  →  3% total discount (TD25K)
Invoice ≥ $50,000  →  5% total discount (TD50K)
```

Only customers assigned to the [INSTTD](../customer-discount-groups/records/INSTTD.md) customer discount group are eligible.

## Company Configuration

- [Contoso Publishing](../../configs/contoso-publishing/total-discount-groups.md)
