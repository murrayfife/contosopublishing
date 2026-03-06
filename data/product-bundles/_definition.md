## Definition

Product bundles are **curated sets of released products** sold together as a single sellable unit. A bundle groups multiple individual products (machines, accessories, consumables, etc.) into a combined offering at a specific price point. Bundles are versioned to track changes in product mix over time.

## Structure

Each product bundle record documents the following data sections.

### Core properties

| Property              | Description                                                  |
| --------------------- | ------------------------------------------------------------ |
| Bundle ID             | Unique bundle identifier (BDL prefix + 5-digit number)       |
| Bundle Name           | Display name                                                 |
| Search Name           | Abbreviated lookup name (BDL-{prefix}-{descriptor})          |
| Target Segment        | Customer segment (e.g. Retail, Wholesale, Education)         |
| Lifecycle State       | e.g. ACTIVE, DRAFT, RETIRED                                  |
| Current Version       | Active version number (e.g. v2)                              |
| Effective Date        | Date the current version became active                       |
| Currency              | Pricing currency (e.g. USD)                                  |
| Bundle Price          | Combined selling price for the current version               |
| Component Total       | Sum of individual component prices at list                   |
| Savings               | Discount amount vs. buying components individually           |

### Version history

Each bundle maintains a version history to track changes in product mix over time. When the product selection changes (items added, removed, or substituted), a new version is created.

| Column           | Description                                              |
| ---------------- | -------------------------------------------------------- |
| Version          | Version label (v1, v2, v3, …)                           |
| Effective Date   | Date this version became active                          |
| Status           | ACTIVE (current), SUPERSEDED (replaced), DRAFT (planned)|
| Change Summary   | Brief description of what changed from prior version     |

### Bundle components (per version)

Each version defines the included products:

| Column           | Description                                              |
| ---------------- | -------------------------------------------------------- |
| Item Number      | Released product item number (linked to product record)  |
| Product Name     | Display name of the included product                     |
| Quantity          | Number of units included in the bundle                   |
| Unit             | Unit of measure                                          |
| Component Role   | Role in the bundle (e.g. Primary, Accessory, Consumable) |
| Substitutable    | Whether the customer may swap for an equivalent product  |
| Substitution Group | Group label for products that can substitute each other |

### Substitution options

When a component is marked as substitutable, the available alternatives are listed:

| Column           | Description                                              |
| ---------------- | -------------------------------------------------------- |
| Substitution Group | Matches the group label on the component                |
| Item Number      | Alternative product item number                          |
| Product Name     | Alternative product display name                         |
| Price Adjustment | Price delta vs. the default component (e.g. +$0, +$50)  |

## Scope

Product bundles are company-specific. A bundle is only valid for companies where all of its component products have been released.

Bundles do not replace BOM structures — they are a **sales-facing concept** that defines what the customer sees and buys, not a manufacturing or warehouse assembly.

## Rules

- Each bundle must have a unique Bundle ID within the company.
- A bundle must contain at least two distinct released products.
- Only one version may have ACTIVE status at any time; previous versions are SUPERSEDED.
- When a component product's lifecycle state changes to RETIRED, the bundle version must be updated to substitute or remove that product.
- Substitutable components must have at least one alternative listed in the substitution options.
- Bundle pricing should reflect a discount vs. purchasing components individually.

## Bundle ID naming convention

The bundle ID follows the standard item number pattern: `BDL{NNNNN}`

**Numeric portion** (5 digits):

- **First 2 digits** — bundle category:

| Code | Category              |
| ---- | --------------------- |
| 10   | Home / Retail         |
| 20   | Commercial / B2B      |
| 30   | Education / Training  |
| 40   | Seasonal / Promotional|

- **Last 3 digits** — sequence within category (010, 020, 030, …)

## Search name convention

`BDL-{CATEGORY}-{DESCRIPTOR}`

| Segment   | Description                                    |
| --------- | ---------------------------------------------- |
| BDL       | Fixed prefix for all bundles                   |
| CATEGORY  | HME (Home), COM (Commercial), EDU (Education), SEA (Seasonal) |
| DESCRIPTOR| Abbreviated bundle name (e.g. BARISTA, COFSHP) |
