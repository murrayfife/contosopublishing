## Item group posting account setup

Step-by-step procedure for configuring inventory posting accounts on a new item group in D365.

**Data source:** The posting accounts listed below are the standard defaults based on the ARTICL item group configuration. Apply these to every new item group unless a specific account override is documented in the item group's record file.

### Prerequisites

- The item group record must already exist in D365.
- All referenced main accounts must exist in the company's chart of accounts.
- The user must have access to the **Item groups** form.

### Form details

**Form:** `InventItemGroup` (Display) — **Item groups** page

The form has an item group grid at the top and four embedded posting grids accessible via tabs at the bottom:

| Tab | Grid Control | Entry Control | Posting Types |
| --- | --- | --- | --- |
| Sales order | `SalesLedgerDimensionGrid` | `SalesSegmentedEntry` | 21 account types |
| Purchase order | `PurchLedgerDimensionGrid` | `PurchSegmentedEntry` | 18 account types |
| Inventory | `InventLedgerDimensionGrid` | `InventSegmentedEntry` | 25 account types |
| Production | `ProdLedgerDimensionGrid` | `ProdSegmentedEntry` | 14 account types |

### Procedure

1. Open **Item groups** (`InventItemGroup`, Display) in the correct company.
2. Select the target item group row in the top grid.
3. For each posting tab (Sales order, Purchase order, Inventory, Production):
   a. Click the tab to reveal the posting grid.
   b. For each row in the grid, select the row and enter the main account in the segmented entry control.
   c. Leave rows marked ⬜ below empty — they are not applicable to standard item groups.

> **Concurrency note:** When setting accounts via MCP automation, D365 may throw "Cannot edit a record — updated by another user" after 2–3 rapid changes. Close and reopen the form between small batches to avoid this error.

---

## Default Posting Accounts

The following accounts should be applied to all new item groups. Rows marked ⬜ are intentionally left blank and should not be populated.

### Sales Order (21 account types)

| Account Type | Main Account | Account Name |
| --- | --- | --- |
| Cost of units, delivered | 140020 | Finished Goods receipts |
| Cost of goods sold, delivered | 500100 | COGS - Finished Goods |
| Cost of units, invoiced | 140020 | Finished Goods receipts |
| Cost of goods sold, invoiced | 500100 | COGS - Finished Goods |
| Revenue | 401100 | Product Sales |
| Discount | 600181 | Discount & Allowances Received |
| Commission | 602150 | Commission expense |
| Commission offset | 211500 | Commissions payable |
| Deferred revenue on delivery | 401400 | Accrued Sales (Shipped Not Invoiced) |
| Deferred revenue offset on delivery | 130100 | Trade Receivables - Domestic |
| Deferred revenue recognition | 401100 | Product Sales |
| Deferred cost of goods sold | 500100 | COGS - Finished Goods |
| Deferred sales tax on delivery | 221100 | Sales Tax Payable - Clearing |
| Partial invoice revenue clearing | 401100 | Product Sales |
| Customer prepayment | 212160 | Customer deposits |
| Goods shipped | 142300 | Inventory Clearing - Shipped, un-invoiced |
| Goods shipped offset | 401400 | Accrued Sales (Shipped Not Invoiced) |
| Sales return | 401100 | Product Sales |
| Sales cancelling | 401100 | Product Sales |
| Credit note | 401100 | Product Sales |
| Sales for free | 601600 | Promotional expense |

### Purchase Order (18 account types — 5 left blank)

| Account Type | Main Account | Account Name |
| --- | --- | --- |
| Cost of purchased materials received | 140020 | Finished Goods receipts |
| Purchase expenditure, un-invoiced | 140920 | Raw materials receipts |
| Cost of purchased materials invoiced | 140020 | Finished Goods receipts |
| Purchase expenditure for product | 140920 | Raw materials receipts |
| Discount | 403160 | Purchase Cash Discounts |
| Fixed receipt price profit | | ⬜ Not using fixed receipt price |
| Fixed receipt price loss | | ⬜ Not using fixed receipt price |
| Fixed receipt price offset | | ⬜ Not using fixed receipt price |
| Charge | 600120 | Freight/transportation in |
| Stock variation | 510520 | Inventory Adjustment |
| Purchase, accrual | 211310 | Invoice Pending Approval |
| Accrued sales tax on receipt | 150700 | Purchase Accrued Sales Tax on Receipt |
| Purchase price variance | 510310 | Purchase Price Variance |
| Fixed asset receipt | 131100 | Prepaid Expenses |
| Prepayment | 131500 | Vendor Prepayments |
| Purchase expenditure for expense | 600150 | Other miscellaneous expenses |
| Landed cost goods in transit | | ⬜ Landed Cost module not used |
| Landed cost charge accrual | | ⬜ Landed Cost module not used |

### Inventory (25 account types — 7 left blank)

| Account Type | Main Account | Account Name |
| --- | --- | --- |
| Fixed receipt price profit | | ⬜ Not using fixed receipt price |
| Fixed receipt price loss | | ⬜ Not using fixed receipt price |
| Inventory issue | 140020 | Finished Goods receipts |
| Inventory expenditure, loss | 510500 | Inventory Profit/Loss |
| Inventory receipt | 140020 | Finished Goods receipts |
| Inventory expenditure, profit | 510500 | Inventory Profit/Loss |
| Inventory cost revaluation | 510330 | Inventory Cost Revaluation |
| Inter-unit payable | 211225 | Inter-unit Payable |
| Inter-unit receivable | 130350 | Inter-unit Receivable - Domestic |
| Cost change variance | 510320 | Cost Change Variance |
| Rounding variance | 618900 | Miscellaneous expense |
| Fixed asset issue | | ⬜ Articles are not fixed assets |
| Issue | 140050 | Finished Goods issues |
| Receipt | 140020 | Finished Goods receipts |
| Unrealized gain | 801600 | Currency adjustment profits - Unrealized |
| Unrealized loss | 801400 | Currency adjustment loss - Unrealized |
| Goods in transit | 142700 | Goods in Transit |
| Scrap | 510500 | Inventory Profit/Loss |
| Interim transit | 142800 | Interim Transit Clearing |
| Price difference for moving average | | ⬜ Not using moving average costing |
| Cost revaluation for moving average | | ⬜ Not using moving average costing |
| Catch weight loss account | | ⬜ Not a catch weight item |
| Catch weight profit account | | ⬜ Not a catch weight item |
| Rounding - Loss | 618160 | Rounding difference |
| Rounding - Profit | 618160 | Rounding difference |

### Production (14 account types — 2 left blank)

| Account Type | Main Account | Account Name |
| --- | --- | --- |
| Estimated cost of materials consumed | 140020 | Finished Goods receipts |
| Estimated cost of materials consumed, WIP | 150150 | Production WIP-Materials |
| Estimated manufactured cost | 140020 | Finished Goods receipts |
| Estimated manufactured cost, WIP | 150150 | Production WIP-Materials |
| Cost of materials consumed | 140020 | Finished Goods receipts |
| Cost of materials consumed, WIP | 150100 | Production WIP-Clearing |
| Manufactured cost | 140020 | Finished Goods receipts |
| Manufactured cost, WIP | 150100 | Production WIP-Clearing |
| Production price variance | 510340 | Production Price Variance |
| Production lot size variance | 510370 | Production Lot Size Variance |
| Production quantity variance | 510350 | Production Quantity Variance |
| Production substitution variance | 510360 | Production Substitution Variance |
| Lean service WIP receipt | | ⬜ Not using lean manufacturing |
| Lean service WIP clearing | | ⬜ Not using lean manufacturing |

---

## Summary

| Grid | Total Types | Populated | Blank (N/A) |
| --- | --- | --- | --- |
| Sales Order | 21 | 21 | 0 |
| Purchase Order | 18 | 13 | 5 |
| Inventory | 25 | 18 | 7 |
| Production | 14 | 12 | 2 |
| **Total** | **78** | **64** | **14** |

The 14 blank entries cover features not in use: fixed receipt price costing (5), landed cost module (2), moving average costing (2), catch weight items (2), lean manufacturing (2), and fixed asset issue (1).
