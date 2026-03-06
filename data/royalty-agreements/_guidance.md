## Royalty agreement data entry

Step-by-step procedure for creating a royalty agreement and adding lines in D365.

**Data source:** Agreement details come from the vault record file under `data/royalty-agreements/records/`. Each record specifies the header properties and all lines with their items, roles, amount types, and rates.

### Prerequisites

- The author vendor must already exist in D365 under the [AUTHRS](../vendor-groups/records/AUTHRS.md) vendor group.
- All released products referenced by the agreement lines must exist in D365.
- Ledger accounts 211350 (Accrual) and 600150 (Expense) must exist in the chart of accounts.
- The user must have access to the **Royalty agreements** form.

### Form details

**Form:** `MCRRoyaltyTable` (Display) — **Royalty agreements** page

The form has a header grid (`RoyaltyGrid`) at the top and line-level detail tabs below:

| Tab | Tab Name | Purpose |
| --- | --- | --- |
| Lines | `RoyaltyLines` | Line grid showing all royalty lines for the selected agreement |
| General | `RoyaltyTableGeneral` | Line-level general properties |
| Selection | `Items` | Products assigned to the selected line |
| Royalty amounts | `RoyaltyLevels` | Pricing tier grid with From/To/Value columns |

### Key controls

| Control | Type | Purpose |
| --- | --- | --- |
| `MCRRoyaltyTable_RoyaltyCode` | Input | Royalty code — enter as `{VendorAccount} \| {ItemNumber}` |
| `MCRRoyaltyTable_RoyaltyAmtType` | Combobox | Amount type: `0` = Amount per unit, `1` = Fixed amount, `2` = Percentage |
| `MCRRoyaltyTable_Description` | Input | Line description — enter as `{AuthorName} \| {ProductName}` |
| `MCRRoyaltyTablePricing_RoyaltyValue` | Real | The royalty rate/amount in the Royalty amounts tab |
| `MCRRoyaltyItemCode_ItemID` | Input | Item number in the Selection tab |
| `Code_UnitID` | Input | Unit of measure in the Selection tab |
| `AddProductsCodeCmdButton` | Button | "Add lines" — creates an inline editable row (preferred) |
| `AddProductsCodeButton` | Button | "Add" — opens a slow product picker dialog (avoid) |
| `NewLineGridCmdButton` | Button | "Add line" — creates a new royalty line in the Lines tab |
| `AccountsOvr_LedgerDimension` | SegmentedEntry | Accrual account (header level) |
| `AccountsOvr_OffsetLedgerDimension` | SegmentedEntry | Expense account (header level) |

### Procedure: Create header

1. Open **Royalty agreements** (`MCRRoyaltyTable`, Display) in company CPUB.
2. Click **New** (`SystemDefinedNewButton`) to create a new header row.
3. In the `OverviewGrid_RoyaltyContract` field, type the agreement ID (e.g., "RA10001"). There is no auto-number — the ID must be entered manually.
4. Set the vendor account (`OverviewGrid_VendAccount`) to the author vendor.
5. Set the unit (`OverviewGrid_UnitID`) to "ea".
6. Set the currency (`Currency_Currency`) to "USD".
7. Set the start date (`OverviewGrid_EffectiveFromDate`) and end date (`OverviewGrid_EffectiveToDate`).
8. Open the **General** tab (`TabPageGeneral`) if needed to set:
   - Payment term (e.g., RTLYM for monthly).
   - Cumulate sales by (default: Invoice).
9. Set the accrual account (`AccountsOvr_LedgerDimension`) to 211350 and expense account (`AccountsOvr_OffsetLedgerDimension`) to 600150.
10. Save the form.

### Procedure: Add a royalty line

Repeat this sequence for each line in the agreement.

**Step 1 — Create the line:**

1. Open the **Lines** tab (`RoyaltyLines`).
2. Click **Add line** (`NewLineGridCmdButton`) to insert a new line.
3. Set `MCRRoyaltyTable_RoyaltyCode` to `{VendorAccount} | {ItemNumber}` (e.g., "200001 | PUB10010").
4. Set `MCRRoyaltyTable_RoyaltyAmtType` to the correct amount type:
   - `2` — Percentage (for all book and e-book royalties)
   - `1` — Fixed amount (for Editor-in-Chief annual stipends)
   - `0` — Amount per unit (for editorial board per-review fees)
5. Set `MCRRoyaltyTable_Description` to `{AuthorName} | {ProductName}` (e.g., "Dr. Elena Vasquez | The Complete Guide to Coffee Origins").

**Step 2 — Set the royalty value:**

6. Open the **Royalty amounts** tab (`RoyaltyLevels`).
7. The pricing grid will show a default row with Value = 1.0000. Set `MCRRoyaltyTablePricing_RoyaltyValue` to the correct rate:
   - For percentages: the rate number (e.g., 12 for 12%, 20 for 20%)
   - For fixed amounts: the dollar amount (e.g., 4000 for $4,000)
   - For per-unit amounts: the dollar amount per unit (e.g., 350 for $350/review)

**Step 3 — Assign the product:**

8. Open the **Selection** tab (`Items`). The `RoyaltyItemCodeGrid` will be empty.
9. Click **Add lines** (`AddProductsCodeCmdButton`) — this creates an inline editable row. Do **not** use the "Add" button (`AddProductsCodeButton`) as it opens a slow modal dialog.
10. Set `MCRRoyaltyItemCode_ItemID` to the released product number (e.g., "PUB10010").
11. Set `Code_UnitID` to "ea".

**Step 4 — Save:**

12. Save the form. D365 will confirm "Form MCRRoyaltyTable_form saved successfully."

> **Important:** Each line has its own independent Selection (items) list and Royalty amounts grid. When you navigate between lines in the Lines tab, the Selection and Royalty amounts tabs update to show that line's data.

### Header defaults

The following header-level defaults apply to all lines and generally do not need to be changed:

| Setting | Default | Control |
| --- | --- | --- |
| Unit type | Inventory unit | `OverviewGrid_UnitType` = 1 |
| Unit of measure royalty option | Convert | `OverviewGrid_RoyaltyUOMOption` = 0 |
| Calculation date type | Created | `OverviewGrid_CalcDates` = 0 |
| Cumulate sales by | Invoice | `Cumulate_CumulateSalesBy` = 0 |
| Taken from | Gross | `Price_RoyaltyTakenFrom` = 0 |
| Calculate by | Quantity | `LineBreaks_RoyaltyLineBreakType` = 0 |

### Tips for MCP automation

- **Use "Add lines" not "Add":** The `AddProductsCodeCmdButton` ("Add lines") creates an inline row that can be filled immediately. The `AddProductsCodeButton` ("Add") opens the `RetailAddItems` dialog which is slow and harder to automate.
- **Save after each line:** Save after completing each line rather than batching multiple lines. This prevents data loss if a later step fails.
- **Tab switching is required:** You must explicitly open each sub-tab (Lines → Royalty amounts → Selection) during line creation. The form does not auto-navigate between them.
- **Amount type before value:** Set the amount type (`MCRRoyaltyTable_RoyaltyAmtType`) before navigating to the Royalty amounts tab, as the type affects how the value is interpreted.
