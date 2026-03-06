## Definition

Product lifecycle states control **which business processes are enabled or blocked** for released products and product variants. Each product is assigned a lifecycle state that determines whether it can be used in transactions such as sales orders, purchase orders, production, inventory movements, and planning.

## Structure

Each lifecycle state record contains the following properties.

| Property                          | Description                                                        |
| --------------------------------- | ------------------------------------------------------------------ |
| State                             | Unique lifecycle state identifier                                  |
| Description                       | Human-readable description                                         |
| Is Active for Planning            | Whether products in this state are included in master planning      |
| Is Default on Product Release     | Whether this state is applied by default when releasing to a legal entity |

### Enabled business processes

Each lifecycle state defines policies for the following business processes:

| Process Area | Processes                                                    |
| ------------ | ------------------------------------------------------------ |
| Sales        | Sales order, Sales quotation, Sales picking list, Return order |
| Planning     | WBS estimate for items, Item forecast                         |
| Purchasing   | Purchase order, Request for quote                             |
| Inventory    | Inventory transfer, Inventory journals, Inventory movement, Inventory adjustment |
| Production   | Production order, Production BOM, Production picking list, BOM report as finished |

Each process can be set to **Enabled**, **Blocked**, or **Enabled with warning**.

## Scope

Lifecycle states are defined at the **system level** and are available to all legal entities.

## Rules

- A product's lifecycle state controls which transactions can be created for that product.
- Products in a **blocked** state cannot be used in the blocked process types.
- Products in a state where **Is Active for Planning** is No are excluded from master planning and BOM-level calculations.
