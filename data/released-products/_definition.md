## Definition

Released products are **items or services** that have been released to a specific legal entity (company) for use in transactions such as purchasing, manufacturing, and sales.

## Structure

Each released product record documents the following standard data sections.

### Core properties

| Property                | Description                                      | Applies to         |
| ----------------------- | ------------------------------------------------ | ------------------ |
| Item Number             | Unique product identifier                        | All products       |
| Product Name            | Display name                                     | All products       |
| Search Name             | Abbreviated lookup name                          | All products       |
| Product Type            | Item or Service                                  | All products       |
| Product Subtype         | Product or Product master                        | All products       |
| Lifecycle State         | e.g. ACTIVE, TEMPLATE                            | All products       |
| Product Dimension Group | e.g. Finish, Roast, Assortment                   | Product masters    |
| Engineering Category    | Engineering product category                     | Optional           |
| Purchase Unit           | Unit of measure for purchasing                   | All products       |
| Sales Unit              | Unit of measure for sales                        | All products       |
| Inventory Unit          | Unit of measure for inventory                    | All products       |
| BOM Unit                | Unit of measure for BOM                          | All products       |
| Purchase Price          | Base purchase price                              | All products       |
| Sales Price             | Base sales price                                 | All products       |

### Inventory and warehouse

| Property                  | Description                                    |
| ------------------------- | ---------------------------------------------- |
| Storage Dimension Group   | Dimension group for storage (e.g. Ware)        |
| Tracking Dimension Group  | Dimension group for tracking (e.g. None, Batch)|
| Item Model Group          | Inventory valuation method (e.g. FIFO)         |
| Reservation Hierarchy     | Reservation hierarchy assignment               |
| Item Group                | Costing/posting item group                     |
| Unit Sequence Group       | Unit sequence for warehouse operations         |
| Site                      | Default site                                   |
| Warehouse                 | Default warehouse                              |
| Location                  | Default warehouse location                     |

### Purchasing

| Property              | Description                                      |
| --------------------- | ------------------------------------------------ |
| Buyer Group           | Buyer group for purchasing workflows             |
| Primary Vendor        | Default vendor account                           |
| Purchase Currency     | Currency used for purchasing (e.g. KES, BRL)     |
| Country of Origin     | Sourcing country for raw materials               |
| Item Sales Tax Group  | Tax group applied to purchases                   |
| Vendor Rebate Group   | Vendor rebate item group                         |

### Sales

| Property              | Description                                      |
| --------------------- | ------------------------------------------------ |
| Commission Group      | Commission calculation group                     |
| Item Sales Tax Group  | Tax group applied to sales                       |
| Line Discount Group   | Line discount group                              |
| Multiline Discount    | Multiline discount group                         |
| Item Rebate Group     | Customer rebate item group                       |
| Approved Item Group   | Approved customer item group                     |

### Product categories

All category hierarchy assignments for the product. See [Category assignments](#category-assignments) policy below.

### Product attributes

All retail product attributes inherited from the Retail Product Category. See [Product attributes](#product-attributes) policy below.

### Product dimensions (product masters only)

Dimension values assigned to the product master (e.g. Colors for the Finish dimension group).

### Released product variants (product masters only)

The list of released variants with their dimension assignments and lifecycle states.

## Scope

Released products are company-specific. A product must be released to a legal entity before it can be used in that entity's transactions.

Products and product masters are first defined centrally, then released to one or more companies.

## Rules

Each released product must have a unique item number within the company.

Product masters support variants through product dimensions (e.g. color/finish, roast level).

Products with a lifecycle state of TEMPLATE serve as blueprints and are not used directly in transactions.

## Item number naming convention

The item number follows a **prefix + 5-digit numeric** pattern: `{PREFIX}{NNNNN}`

**Prefix** (2–4 letters) identifies the product category:

| Prefix | Category | Prefix | Category |
| ------ | -------- | ------ | -------- |
| CCM | Commercial Coffee Machine | HCM | Home Coffee Machine |
| CEM | Commercial Espresso Machine | HEM | Home Espresso Machine |
| CGM | Commercial Grinder Machine | HGM | Home Grinder Machine |
| CRM | Commercial Roaster Machine | HRM | Home Roaster Machine |
| GCB | Green Coffee Beans | DCB | Decaffeinated Coffee Beans |
| RCB | Roasted Coffee Beans | RDB | Roasted Decaffeinated Beans |
| GRC | Ground Roasted Coffee | GDC | Ground Decaffeinated Coffee |
| SRP | Syrup | CON | Concentrate |
| BAG | Bag | JTE | Jute Sack |
| LBL | Label | FLT | Filter |
| PTC | Pitcher | SCL | Scale |
| TMP | Tamper | RCA | Roasters Choice Assortment |
| CBD | Circuit Board | CPL | Control Panel |
| CRF | Carafe | FSN | Fasteners |
| FTG | Footings | HTG | Heating |
| LHT | Light | PNP | Paint |
| PRV | Pressure Valve | PWR | Power Cord |
| QCT | Testing Kit | SENS | Sensor |
| SLR | Sealing Ring | SWTC | Switch |
| TUB | Tubing (Silicone) | TUBE | Tubing (Rubber) |
| BSK | Basket | CMP | Component (generic) |
| ZCF | ZavaCore Fiber | ZFP | ZavaCore Field Premium Apparel |
| ZFE | ZavaCore Field Elite Apparel | ZSJ | ZavaCore Systems Jersey |
| ZSC | ZavaCore Smart Cleats | ZPD | ZavaCore Pro Data SaaS |
| ZSA | ZavaCore Smart App | CWA | ContosoCore Workforce Apron |
| CWS | ContosoCore Workforce ShiftSmart | CWI | ContosoCore Workforce Insoles |
| CWR | ContosoCore Workforce RoastGuard | CWD | ContosoCore Workforce Data Platform |
| CWM | ContosoCore Workforce Mobile App | | |
| JRN | Journal (periodical) | PUB | Publication (book) |
| TXT | Textbook | RES | Research Methods |
| DIG | Digital Content / Platform | ART | Article (single) |
| PRO | Professional Development | ROY | Royalty (service) |
| MAT | Print Material / Supply | | |

**Numeric portion** (5 digits):

- **First 2 digits** — product line or series (e.g. `10` = first line, `11` = second)
- **Last 3 digits** — variant within the series (`010` = first, `020` = second)
- **`00000`** — reserved for templates (e.g. CCM00000, CMP00000)

**Suffixes:**

- `-1`, `-2` etc. denote subassemblies of a parent product (e.g. CCM10010-1 = AirPot Reservoir Subassembly)

**Coffee bean origin encoding** (digits 2–3):

| Code | Origin | Code | Origin |
| ---- | ------ | ---- | ------ |
| 10 | Columbian | 20 | Guatemalan |
| 11 | Brazilian | 21 | Vietnamese |
| 12 | Indonesian | 22 | Honduran |
| 13 | Mexican | 23 | Peruvian |
| 14 | Kenyan | 24 | Ugandan |
| 15 | Costa Rican | 25 | Tanzanian |
| 16 | Ethiopian | 26 | Nicaraguan |
| 17 | Hawaiian | 27 | Papua New Guinean |
| 18 | Indian | 28 | Rwandan |
| 19 | Moroccan | 29 | Jamaican |

**Coffee bean pack size** (last digit): `0` = bulk, `1` = 10 oz, `2` = 5 lb

## Search name naming convention

The search name follows a **dash-separated** pattern: `{CATEGORY}-{ITEM_PREFIX}-{DESCRIPTOR}(-{VARIANT})`

**Segment 1 — Category** identifies the broad product group:

| Code | Category |
| ---- | -------- |
| SCM | Commercial Coffee Machines |
| SEM | Commercial Espresso Machines |
| SGM | Commercial Grinder Machines |
| SRM | Commercial Roaster Machines |
| MCH | Home Machines (all types) |
| WCB | Whole Coffee Beans (green, decaf) |
| GCB | Ground Coffee Beans (roasted, decaf) |
| RCB | Roasted/Decaf Beans (roasted, roasted decaf) |
| SRP | Syrups |
| BEV | Beverages/Concentrates |
| CMP | Components |
| PKG | Packaging |
| ACC | Accessories |
| KIT | Kits |
| ZCR | ZavaCore Raw Materials/Fiber |
| ZAP | ZavaCore Apparel (B2C) |
| ZPR | ZavaCore Professional (B2B) |
| ZSV | ZavaCore Services |
| CWK | ContosoCore Workwear |
| CWV | ContosoCore Workforce Services |
| PUB | Publishing (books, journals, articles) |

**Segment 2 — Item prefix** matches the item number prefix (e.g. CCM, HCM, GDC)

**Segment 3 — Descriptor** is an abbreviated product name (e.g. APOT = AirPot, SMRT300 = Smart Brew 300, COLU = Columbian)

**Segment 4+ — Variant** (optional) adds size, subassembly, or variant detail:
- Size: `10OZ`, `5LB`, `24OZ`, `1GAL`, `64OZ`
- Subassembly: `RESVR`, `HEAT`, `RSV`
- Model: `XL`, `LITE`, `DUO`, `QTRO`
- Template: `TMPLT`

## Product policy

### Category assignments

Every released product must be assigned to all applicable category hierarchies. At a minimum, the following category hierarchies should be evaluated for each product:

| Category Hierarchy            | Purpose                                          |
| ----------------------------- | ------------------------------------------------ |
| Coffee                        | Internal product classification                  |
| Procurement - Office Supplies | Procurement category for purchasing workflows    |
| Retail Product Category       | Retail channel classification and attributes     |
| Sales hierarchy               | Sales reporting and commission structures         |

A product may be assigned to multiple categories within the same hierarchy when it belongs to more than one classification (e.g. both GREEN COFFEE BEANS and GROUND COFFEE under Sales hierarchy).

### Product attributes

Product attributes must be populated for every released product that has category-driven attributes. Attributes are inherited from the **Retail Product Category** assignment and must be reviewed and updated to reflect the specific product.

- After assigning a product to a Retail Product Category, open **Product attributes** and verify that all inherited attributes have correct values.
- Do not leave attributes with default or placeholder values inherited from another product. Update them to match the actual product characteristics.
- If the required attribute value does not exist in the attribute type's option list, request that the attribute type be extended before completing the product setup.

### Sourcing origins

Coffee bean products (green, roasted, decaffeinated, and ground) are purchased from the following sourcing origins. Each origin maps to a specific origin code (used in item number encoding) and a local purchasing currency.

| Origin Code | Country      | Currency | Currency Name        |
| ----------- | ------------ | -------- | -------------------- |
| 10          | Colombia     | COP      | Colombian Peso       |
| 11          | Brazil       | BRL      | Brazilian Real       |
| 12          | Indonesia    | IDR      | Rupiah               |
| 13          | Mexico       | MXN      | Mexican Peso         |
| 14          | Kenya        | KES      | Kenyan Shilling      |
| 15          | Costa Rica   | CRC      | Costa Rican Colón    |
| 16          | Ethiopia     | ETB      | Ethiopian Birr       |
| 17          | Hawaii (US)  | USD      | US Dollar            |
| 18          | India        | INR      | Indian Rupee         |
| 19          | Morocco      | MAD      | Moroccan Dirham      |
| 20          | Guatemala    | GTQ      | Quetzal              |
| 21          | Vietnam      | VND      | Dong                 |
| 22          | Honduras     | HNL      | Lempira              |
| 23          | Peru         | PEN      | Sol                  |
| 24          | Uganda       | UGX      | Uganda Shilling      |
| 25          | Tanzania     | TZS      | Tanzanian Shilling   |
| 26          | Nicaragua    | NIO      | Cordoba Oro          |
| 27          | Papua New Guinea | PGK  | Kina                 |
| 28          | Rwanda       | RWF      | Rwanda Franc         |
| 29          | Jamaica      | JMD      | Jamaican Dollar      |

When creating or updating coffee bean products for a given origin, ensure:

- The **Purchase Currency** is set to the origin's local currency.
- The **Country of Origin** is set to the sourcing country.
- The **Primary Vendor** is a vendor registered in the sourcing country.
