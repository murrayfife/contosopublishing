## Definition

Multiline discount groups classify items for **multiline trade agreement discounts**. These discounts are calculated across multiple order lines when items from the same group exceed quantity or amount thresholds.

## D365 Form Reference

| Property | Value |
| -------- | ----- |
| Menu item | `PriceDiscGroup_Invent` (Display) |
| Form name | `PriceDiscGroup` |
| Caption | Item discount groups |
| Navigation | Sales and Marketing > Setup > Price > Item discount groups |
| URL | [https://mufifedemo46.operations.dynamics.com/?mi=PriceDiscGroup_Invent&cmp=CPUB](https://mufifedemo46.operations.dynamics.com/?mi=PriceDiscGroup_Invent&cmp=CPUB) |
| Filter | Set the **Show** dropdown to **Multiline disc. group** |

## Structure

Each multiline discount group record contains the following properties.

| Property     | Description                                            |
| ------------ | ------------------------------------------------------ |
| Price Group  | Unique code identifying the multiline discount group   |
| Name         | Human-readable description                             |

## Scope

Multiline discount groups are defined at the **company level**.

## Rules

- Multiline discounts aggregate quantities across order lines for items in the same group.
- The discount is applied when the combined quantity or amount meets trade agreement thresholds.
- Unlike line discounts, multiline discounts consider the total across multiple lines.
