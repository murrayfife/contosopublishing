# Sales Orders

## Definition

A **Sales Order** documents a customer's request to purchase goods or services. Each sales order captures the customer, ordered items with quantities and prices, delivery requirements, and payment terms. Sales orders are the primary revenue transaction document in Dynamics 365 Finance & Operations.

## D365 Form Reference

| Property | Value |
| -------- | ----- |
| Menu item | `SalesTableListPage` (Display) |
| Form name | `SalesTable` |
| Caption | All sales orders |
| Navigation | Accounts receivable > Orders > All sales orders |
| URL | [https://mufifedemo46.operations.dynamics.com/?mi=SalesTableListPage&cmp=CPUB](https://mufifedemo46.operations.dynamics.com/?mi=SalesTableListPage&cmp=CPUB) |

## Structure

| Property | Description |
| -------- | ----------- |
| Sales order | System-generated order number |
| Order date | Date the order was created |
| Customer account | Customer placing the order |
| Customer name | Name of the customer (from customer master) |
| Customer group | Classification of the customer |
| Origin | Channel through which the order was received |
| Customer reference | Customer's purchase order number |
| Payment terms | Terms governing when payment is due |
| Currency | Transaction currency (defaults from customer) |
| Status | Order lifecycle state |
| Requested delivery date | Date the customer requests delivery |

### Order Lines

| Property | Description |
| -------- | ----------- |
| Item number | Released product being sold |
| Description | Product name (defaults from product master) |
| Quantity | Number of units ordered |
| Unit | Unit of measure (defaults from product) |
| Unit price | Price per unit (defaults from active trade agreement) |
| Line amount | Quantity × Unit price |

## Scope

Sales orders are **per-company** (legal entity). Each sales order belongs to a single legal entity and references a customer within that entity.

## Status Lifecycle

| Status | Description |
| ------ | ----------- |
| Open | Order created, not yet confirmed |
| Confirmed | Order confirmed with customer, awaiting fulfillment |
| Picked | Items picked from warehouse (physical goods) |
| Packed | Items packed for shipment |
| Invoiced | Order invoiced and revenue recognized |

## Rules

- Prices default from active trade agreements matching the item, account code, currency, and date range
- A sales order must have at least one line item
- Customer must exist and not be stopped for sales transactions
- Payment terms default from the customer master but can be overridden per order
- Sales order origin tracks the intake channel for reporting, pricing rules, and discount eligibility
- Inspection (INSP) orders use zero or near-zero pricing per author/reviewer agreements
- Special pricing and discounts are mutually exclusive on a single line
