## Definition

Customer discount groups classify customers for **discount-type trade agreements** — specifically line discounts, multiline discounts, and total discounts. They are separate from customer price groups (which govern fixed-price agreements) and from customer classification groups (which are used for reporting and defaults).

In Dynamics 365 Finance & Operations, customer discount groups are maintained under **Sales and Marketing > Setup > Price > Customer discount groups**. Each customer is assigned to a discount group on their customer record (Customer master > Price tab > Customer discount group field).

## D365 Form Reference

| Property | Value |
| -------- | ----- |
| Menu item | `PriceDiscGroup_Cust` (Display) |
| Form name | `PriceDiscGroup` |
| Caption | Customer price/discount groups |
| Navigation | Sales and Marketing > Setup > Price > Customer price/discount groups |
| URL | [https://mufifedemo46.operations.dynamics.com/?mi=PriceDiscGroup_Cust&cmp=CPUB](https://mufifedemo46.operations.dynamics.com/?mi=PriceDiscGroup_Cust&cmp=CPUB) |
| Filter | Use the **Show** dropdown to switch between Price group, Line discount group, Multiline disc. group, and Total discount group |

## Structure

Each customer discount group record contains the following properties.

| Property | Description |
| -------- | ----------- |
| Group Code | Unique code identifying the customer discount group |
| Name | Human-readable description |
| Discount Type | The trade agreement journal type this group applies to: Line discount, Multiline discount, or Total discount |

## Scope

Customer discount groups are defined at the **company level** within Contoso Publishing (CPUB).

## Relationship to Trade Agreements

| Discount Type | Journal Type | Customer Relation | Item Relation |
| ------------- | ------------ | ----------------- | ------------- |
| Line discount | Line discount (sales) | Customer discount group | Line discount group |
| Multiline discount | Multiline discount (sales) | Customer discount group | Multiline discount group |
| Total discount | Total discount (sales) | Customer discount group | — |

Customer discount groups define the **customer dimension** of discount trade agreements. Combined with the item dimension (line or multiline discount groups), they form the intersection that determines applicable discount rates.

## Rules

- A customer may be assigned to **one line discount group**, **one multiline discount group**, and **one total discount group** simultaneously — they are independent.
- Discount group assignments are separate from price group assignments.
- When both individual customer and group-level discounts exist, the system uses the best price (lowest price / highest discount) based on the trade agreement configuration.
