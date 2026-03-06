## Definition

Line discount groups classify items for **line-level trade agreement discounts**. Items in the same group share the same line discount trade agreement pricing rules.

## D365 Form Reference

| Property | Value |
| -------- | ----- |
| Menu item | `PriceDiscGroup_Invent` (Display) |
| Form name | `PriceDiscGroup` |
| Caption | Item discount groups |
| Navigation | Sales and Marketing > Setup > Price > Item discount groups |
| URL | [https://mufifedemo46.operations.dynamics.com/?mi=PriceDiscGroup_Invent&cmp=CPUB](https://mufifedemo46.operations.dynamics.com/?mi=PriceDiscGroup_Invent&cmp=CPUB) |
| Filter | Set the **Show** dropdown to **Line discount group** |

## Structure

Each line discount group record contains the following properties.

| Property     | Description                                       |
| ------------ | ------------------------------------------------- |
| Price Group  | Unique code identifying the line discount group   |
| Name         | Human-readable description                        |

## Scope

Line discount groups are defined at the **company level**.

## Rules

- Line discount groups are used in trade agreements to define percentage or amount discounts for items.
- Discounts are applied per sales order line based on the item's group assignment.
- Trade agreements can be defined for combinations of customer groups and line discount groups.
