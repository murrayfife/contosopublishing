## Definition

Item model groups define the **inventory valuation method** and control how inventory transactions are posted to the general ledger. They determine whether a product is stocked, how costs are calculated, and how physical and financial inventory updates are handled.

## Structure

Each item model group record contains the following core properties.

| Property         | Description                                                    |
| ---------------- | -------------------------------------------------------------- |
| Item Model Group | Unique code identifying the item model group                   |
| Name             | Human-readable description                                     |
| Inventory Model  | Valuation method (FIFO, LIFO, Weighted avg., Standard cost)    |
| Stocked Product  | Whether products in this group maintain on-hand inventory       |

### Costing Method & Cost Recognition

| Property                                    | Description                                                               |
| ------------------------------------------- | ------------------------------------------------------------------------- |
| Include Physical Value                      | Include physically updated transactions in running average cost            |
| Fixed Receipt Price                         | Use a fixed cost price on product receipts                                 |
| Post Physical Inventory                     | Post physical transactions (receipts/issues) to the general ledger         |
| Post Financial Inventory                    | Post financial transactions (invoices) to the general ledger               |
| Post to Deferred Revenue Account on Sales Delivery | Post revenue to deferred account at packing slip, recognize at invoice |
| Accrue Liability on Product Receipt         | Accrue a liability when product receipt is posted                          |

### Inventory Policies

| Property                          | Description                                                             |
| --------------------------------- | ----------------------------------------------------------------------- |
| Physical Negative Inventory       | Allow inventory to go physically negative                                |
| Financial Negative Inventory      | Allow inventory to go financially negative                               |
| Quarantine Management             | Enable quarantine order management on receipt                            |
| Registration Requirements         | Require registration before product receipt can be posted                 |
| Receiving Requirements            | Require receiving before invoice can be posted                            |
| Picking Requirements              | Require picking before packing slip can be posted                         |
| Deduction Requirements            | Require deduction processing                                              |
| FIFO Date-Controlled              | Use item date for FIFO settlement sequence                                |
| Same Batch Selection              | Constrain sales to a single batch per order line                          |
| FEFO Date-Controlled              | Use First Expired, First Out for batch reservation                        |
| Item Sales Reservation            | Reservation method (None, Manual, Automatic)                              |
| Approved Vendor Check Method      | Level of approved vendor enforcement (No check, Warning only, Not allowed) |

## Scope

Item model groups are defined at the **system level** and are available to all legal entities.

## Rules

- The **inventory model** determines how inventory cost is calculated at issue time (FIFO, LIFO, weighted average, or standard cost).
- **Non-stocked** (expense) products do not track on-hand inventory quantities — posting options are disabled.
- **Standard cost** products cannot use Include Physical Value or Fixed Receipt Price — cost is determined by the costing version.
- Posting settings control whether physical and financial inventory updates are posted to the general ledger.
- Negative inventory settings control whether physical or financial negative inventory is allowed.
- The Approved Vendor Check Method is set to **Warning only** for all COCO model groups.
