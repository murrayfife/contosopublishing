## Definition

Customer price groups classify customers into **pricing tiers** for use in trade agreement journals. When a trade agreement is configured at the group level (rather than individual customer account), the customer price group determines which fixed prices apply.

In Dynamics 365 Finance & Operations, customer price groups are maintained under **Sales and Marketing > Setup > Price > Customer price groups**. Each customer is assigned to a price group on their customer record (Customer master > Price tab > Customer price group field).

## D365 Form Reference

| Property | Value |
| -------- | ----- |
| Menu item | `PriceDiscGroup_Cust` (Display) |
| Form name | `PriceDiscGroup` |
| Caption | Customer price/discount groups |
| Navigation | Sales and Marketing > Setup > Price > Customer price/discount groups |
| URL | [https://mufifedemo46.operations.dynamics.com/?mi=PriceDiscGroup_Cust&cmp=CPUB](https://mufifedemo46.operations.dynamics.com/?mi=PriceDiscGroup_Cust&cmp=CPUB) |
| Filter | Set the **Show** dropdown to **Price group** |

## Structure

Each customer price group record contains the following properties.

| Property | Description |
| -------- | ----------- |
| Price Group | Unique code identifying the customer price group |
| Name | Human-readable description |

## Scope

Customer price groups are defined at the **company level** within Contoso Publishing (CPUB).

## Relationship to Trade Agreements

| Agreement Type | Customer Relation | How Price Groups Apply |
| -------------- | ----------------- | ---------------------- |
| Sales price | Customer price group | Fixed prices apply to all customers in the group |
| Sales line discount | Customer discount group (separate entity) | Not used for price groups |

Customer price groups work with trade agreement journal type **Price (sales)** to define the selling price for a group of customers. They differ from customer discount groups, which work with discount-type journals.

## Rules

- Each customer may belong to **one** customer price group.
- Price groups are organized by engagement tier (Platinum, Gold, Silver, Bronze) and business channel.
- When both individual customer and group-level pricing exist, the more specific (individual) pricing takes precedence.
- Price groups should align with the engagement tier model documented in Customer Profile Attributes.
