# Total Discount Groups — Contoso Publishing

[← Back to Contoso Publishing](index.md) · [← Back to Index](../../index.md)

## Source

[Total discount groups data](../../data/total-discount-groups/index.md) · [Definition](../../data/total-discount-groups/_definition.md)

## Overview

Contoso Publishing (CPUB) defines **3 total discount tiers** based on invoice amount thresholds. These provide additional order-level discounts for high-value institutional purchases, applied after line and multiline discounts.

## Tiers

| Threshold Code | Name | Discount Rate | Minimum Amount |
| -------------- | ---- | ------------- | -------------- |
| [TD10K](../../data/total-discount-groups/records/TD10K.md) | Total Discount — $10K Threshold | 2% | $10,000.00 |
| [TD25K](../../data/total-discount-groups/records/TD25K.md) | Total Discount — $25K Threshold | 3% | $25,000.00 |
| [TD50K](../../data/total-discount-groups/records/TD50K.md) | Total Discount — $50K Threshold | 5% | $50,000.00 |

## Eligibility

Only institutional customers assigned to the [INSTTD](../../data/customer-discount-groups/records/INSTTD.md) customer total discount group qualify. Typical qualifying customers include Trey Research, NYCLD, and Southridge Media.

## Interaction with Other Discounts

Total discounts are applied **after** line and multiline discounts have been calculated on the net order amount. They do **not** stack — only the highest qualifying tier applies. Per CRML channel rules, total discounts are suppressed when consortium cascade pricing is active.

## Related

- [Customer discount groups](customer-discount-groups.md) — INSTTD customer group assignment
- [Trade agreements](trade-agreements.md) — source pricing agreements
