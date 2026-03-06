## Definition

Item groups classify inventory items for **ledger posting** and **financial reporting**. Each released product is assigned to an item group that determines the general ledger accounts used for inventory transactions (purchases, sales, inventory adjustments, etc.).

## Structure

Each item group record contains the following properties.

| Property   | Description                                    |
| ---------- | ---------------------------------------------- |
| Item Group | Unique code identifying the item group         |
| Name       | Human-readable description of the group        |

### Setup parameters

Each item group can optionally specify:

| Property                         | Description                                                         |
| -------------------------------- | ------------------------------------------------------------------- |
| Default Item Allocation Key      | Allocation key for demand forecasting                                |
| Item Sales Tax Group (Purchase)  | Default item sales tax group for purchase transactions                |
| Item Sales Tax Group (Sales)     | Default item sales tax group for sales transactions                  |

> In COCO, all three setup parameters are left blank — tax is controlled at the product level.

## Scope

Item groups are defined at the **company level** and control the inventory posting profile accounts.

## Rules

- Every released product must be assigned to an item group.
- The item group determines which ledger accounts are used for inventory-related postings (cost of goods sold, purchase expenditure, inventory receipt, etc.).
- Item groups are used in combination with vendor/customer groups to define posting profiles.
- Warehouse filter codes (1–10) can be enabled per item group for warehouse management filtering.

## Posting Profile

In COCO, inventory posting accounts are configured at the **All** level (shared across all item groups), not per individual group. The following main accounts are assigned:

### Sales Order

| Account Type                             | Main Account |
| ---------------------------------------- | ------------ |
| Cost of units, delivered                 | 140020       |
| Cost of goods sold, delivered            | 500100       |
| Cost of units, invoiced                  | 140020       |
| Cost of goods sold, invoiced             | 500100       |
| Revenue                                  | 401100       |
| Discount                                 | 600181       |
| Commission                               | 602150       |
| Commission offset                        | 211500       |
| Deferred revenue on delivery             | 401400       |
| Deferred revenue offset on delivery      | 130100       |

### Purchase Order

| Account Type                                | Main Account |
| ------------------------------------------- | ------------ |
| Cost of purchased materials received        | 140020       |
| Purchase expenditure, un-invoiced           | 140920       |
| Cost of purchased materials invoiced        | 140020       |
| Purchase expenditure for product            | 140920       |
| Purchase, accrual                           | 211310       |
| Purchase price variance                     | 510310       |
| Fixed asset receipt                         | 131100       |
| Purchase expenditure for expense            | 600150       |

### Inventory

| Account Type                    | Main Account |
| ------------------------------- | ------------ |
| Inventory issue                 | 140020       |
| Inventory expenditure, loss     | 510500       |
| Inventory receipt               | 140020       |
| Inventory expenditure, profit   | 510500       |
| Inventory cost revaluation      | 510330       |
| Inter-unit payable              | 211225       |
| Inter-unit receivable           | 130350       |
| Cost change variance            | 510320       |
| Rounding variance               | 618900       |

### Production

| Account Type                                 | Main Account |
| -------------------------------------------- | ------------ |
| Estimated cost of materials consumed         | 140020       |
| Estimated cost of materials consumed, WIP    | 150150       |
| Estimated manufactured cost                  | 140020       |
| Estimated manufactured cost, WIP             | 150150       |
| Cost of materials consumed                   | 140020       |
| Cost of materials consumed, WIP              | 150100       |
| Manufactured cost                            | 140020       |
| Manufactured cost, WIP                       | 150100       |
| Production price variance                    | 510340       |
| Production lot size variance                 | 510370       |
| Production quantity variance                 | 510350       |
| Production substitution variance             | 510360       |
