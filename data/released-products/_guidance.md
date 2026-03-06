## Product variant documentation

Product masters support variants through product dimensions. When documenting a product master, its variant information should be included in the record file.

**Data source:** Variant data must be retrieved from D365 — it cannot be inferred from existing workspace files.

**Retrieval steps:**

1. Open **Released products** (`EcoResProductDetailsExtendedGrid`, Display) in the correct company.
2. Filter the `HeaderGrid` grid on `InventTable_ItemIdGrid` to the target item number.
3. Click **Product dimensions** (`EcoResProductMasterDimensionPerCompany`) to retrieve the dimension values (e.g. Colors tab for the Finish dimension group).
4. Click **Released product variants** (`EcoResProductVariantsAction`) to retrieve the list of released variants with their dimension assignments and lifecycle states.

**Record file format:** After the main properties table, add:

```
## Product dimensions

### Colors

| Color  | Name   | Description |
| ------ | ------ | ----------- |
| Silver | Silver | Silver      |

## Released product variants

| Product Number                  | Product Name | Search Name | Color  | Lifecycle State |
| ------------------------------- | ------------ | ----------- | ------ | --------------- |
| CCM10010 : : : Silver : :       | AirPot       | AirPot      | Silver | ACTIVE          |
```

Adjust the dimension columns (Color, Size, Configuration, Style) based on the product's **Product Dimension Group**. Only include columns for dimensions that are active for that group.

## Units and prices documentation

Unit of measure and base price values are only available on the product detail form, not the grid list view.

**Data source:** These values must be retrieved from D365 by opening the detail view for each product.

**Retrieval steps:**

1. Open **Released products** (`EcoResProductDetailsExtendedGrid`, Display) in the correct company.
2. Filter the `HeaderGrid` grid on `InventTable_ItemIdGrid` to the target item number.
3. Click the `InventTable_ItemIdGrid` link to open the detail form.
4. Read the following fields:

| Field Name | Tab | Description |
| --- | --- | --- |
| `PurchaseSetup_UnitId` | Purchase | Purchase unit |
| `SalesSetup_UnitId` | Sell | Sales unit |
| `InventoryQuantity_UnitId` | Manage inventory | Inventory unit |
| `TabPagePurchase_PurchaseBasePrice_Price` | Purchase (RealSummary) | Purchase price |
| `TabPageSales_SalesBasePrice_Price` | Sell (RealSummary) | Sales price |

**Note:** The grid view (`HeaderGrid`) only contains item number, product name, search name, product type, subtype, lifecycle state, dimension group, and engineering category. Units and prices require the detail form.

**Record file format:** Add these properties to the main properties table, after Engineering Category:

```
| Purchase Unit           | EA                           |
| Sales Unit              | EA                           |
| Inventory Unit          | EA                           |
| Purchase Price          | 349.00                       |
| Sales Price             | 349.00                       |
```

## Product attributes

Product attributes describe additional characteristics of a released product (e.g. product line, segment, garment type, sensor capabilities). They are defined globally, grouped, assigned to category hierarchies, and then given values on the released product itself.

### Step 1: Create attributes

**Form:** `EcoResAttribute` (Display) — **Attribute** page

1. Click **New** to create each attribute.
2. Set `EcoResAttribute_Name` to the attribute name.
3. Set `EcoResAttributeType` to an attribute type that defines the data type:
   - Use a **TextDomain** type for free-text values (e.g. "Product Line", "Segment").
   - Use a **BooleanDomain** type for Yes/No values (e.g. "Heart Rate Tracking", "Grease Resistant").
4. Save the form after each attribute is created.

### Step 2: Create an attribute group

**Form:** `EcoResAttributeGroup` (Display) — **Attribute groups** page

1. Click **New** to create a new attribute group.
2. Set `EcoResAttributeGroup_Name` to a descriptive name (e.g. "ContosoCore Workforce").
3. Set `EcoResAttributeGroup_FriendlyName` to a display-friendly name.
4. Set `EcoResAttributeGroup_Description` with a description.
5. In the **Attributes** tab, click **Add** (`AddAttributeButton`) for each attribute:
   - Use the lookup on `EcoResAttribute_Name` to select the attribute.
6. Save the form.

### Step 3: Add attributes to category hierarchies

Attributes can be assigned to categories in several hierarchies. The approach differs by hierarchy type.

#### Sales and Procurement hierarchies — via EcoResCategory form

**Form:** `EcoResCategory` (Display)

1. Open the category hierarchy (e.g. Sales hierarchy).
2. In the tree control (`CategoryTreeCtrl`), expand and select the target category (e.g. SMART TEXTILES).
3. Open the **Product attributes** tab, then click **Add** to add each attribute individually.
4. Use the attribute lookup to select each attribute by name.
5. Save after all attributes are added.

#### Procurement hierarchy — via ProcCategoryHierarchyManagement form

**Form:** `ProcCategoryHierarchyManagement` (Display)

1. Click **Edit category hierarchy** (`EditCategoryHierarchy`) to enter edit mode.
2. In the tree (`CategoryTreeCtrl`), select the target category (e.g. SMART TEXTILES).
3. Open the **Category attributes** tab (`CategoryAttributes`).
4. In the `EcoResCategoryAttributeGrid` grid, click **Add** to add each attribute.
5. Use the lookup on `EcoResAttribute_Name` to select the attribute.
6. Save after all attributes are added.

**Setting default values on a procurement category:**

1. On the same form, open the **Category attribute values** tab (`CategoryAttributeValues`).
2. For each attribute in the `EcoResCategoryAttributeCategoryGrid` grid, select the row and set the value:
   - **Text attributes:** Set `EcoResValue_EcoResTextValue_TextValue` to the text value.
   - **Boolean attributes:** Set `EcoResValue_EcoResBooleanValue_BooleanValue` to `1` (Yes) or `0` (No).
3. Save the form.

#### Commerce hierarchy — via attribute groups

For Commerce (Retail) hierarchies and channels, assign the **attribute group** rather than individual attributes:

1. Open the Commerce category hierarchy and select the target category (e.g. the ALL root node).
2. In the **Product attribute groups** section, click **Add** and select the attribute group.
3. Open the Retail channel configuration and add the same attribute group there.

### Step 4: Set attribute values on the released product

**Access path:** `EcoResProductPerCompanyListPage` (Display) → filter to the target item → click **Product attributes** button (`ProductAttributes`)

**Form:** `EcoResAttributeValue` — **Product attribute values** page

This form displays a grid (`AttributeValueGrid`) with columns **Name** and **Value**, listing all attributes inherited from the product's category assignments. Attributes are shown in alphabetical order.

**Setting values:**

1. Select a row in the `AttributeValueGrid` grid.
2. In the **Value** tab (`GeneralTabPage`) below the grid, set the value using the appropriate control:
   - **Text attributes** (TextDomain): Set `ValueStringEdit` to the text value.
   - **Boolean attributes** (BooleanDomain): Set `ValueBooleanEdit` to `1` (Yes) or `0` (No). The grid displays "Yes" or "No".
3. Repeat for each attribute.
4. Save the form.

**Important notes:**

- The `ProductAttributes` button is on the `EcoResProductPerCompanyListPage` list page action pane — it is not accessible from the product detail form.
- The attribute list is read-only in terms of which attributes appear; they are inherited from the category hierarchy assignments. Only the **values** are editable.
- Boolean attributes default to "No" (0) and text attributes default to empty until explicitly set.

### Record file format

After the Product categories table, add a **Product attributes** section:

```
## Product attributes

| Attribute              | Value                       |
| ---------------------- | --------------------------- |
| Product Line           | ContosoCore Workforce       |
| Segment                | B2B                         |
| Garment Type           | Apron                       |
| Target Environment     | Front-of-House              |
| Heart Rate Tracking    | Yes                         |
| Hydration Tracking     | Yes                         |
| Skin Temp Monitoring   | Yes                         |
| Vibration Alerts       | Yes                         |
| Grease Resistant       | Yes                         |
| Liquid Resistant       | Yes                         |
| Industrial Wash Cycles | 100+                        |
| Data Platform          | Individual + Enterprise     |
```
