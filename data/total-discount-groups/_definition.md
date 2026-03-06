## Definition

Total discount groups define **invoice-level discount thresholds** applied through trade agreement journal type **Total discount (sales)**. Unlike line and multiline discounts which operate at the item level, total discounts are calculated on the entire invoice amount.

In Dynamics 365 Finance & Operations, total discount trade agreements are maintained under **Sales and Marketing > Prices and discounts > Trade agreement journals** with journal type "Total discount (sales)." The customer relation is set to a customer total discount group, and the amount thresholds define the discount tiers.

## Structure

Each total discount threshold record contains the following properties.

| Property | Description |
| -------- | ----------- |
| Threshold Code | Unique identifier for the discount threshold |
| Name | Human-readable description |
| Discount Rate | Percentage discount applied when threshold is met |
| Minimum Amount | Minimum invoice total required to trigger the discount |

## Scope

Total discount groups are defined at the **company level** within Contoso Publishing (CPUB).

## Rules

- Total discounts apply after line and multiline discounts have been calculated.
- Only the highest qualifying tier applies — thresholds do not stack.
- Per channel pricing rules, total discounts are suppressed when consortium cascade pricing is active (CRML channel).
- Total discounts are available only to customers assigned to the INSTTD customer discount group.
