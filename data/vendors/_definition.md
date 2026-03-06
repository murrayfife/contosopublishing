## Definition

Vendors are **parties from whom the organization procures goods and services**. Each vendor record is associated with a vendor group that determines default behavior for payment terms, posting profiles, and purchasing processing.

## Structure

Each vendor record documents the following standard data sections.

### Core properties

| Property         | Description                                         |
| ---------------- | --------------------------------------------------- |
| Account          | Unique vendor account number                        |
| Name             | Vendor display name                                 |
| Vendor Group     | Group classification (determines default behaviors) |
| Currency         | Default transaction currency                        |
| Terms of Payment | Payment terms (inherited from group or overridden)  |

## Scope

Vendor records are **company-specific**. Each vendor belongs to exactly one vendor group. The group's default payment terms apply unless overridden at the vendor level.

## Rules

- A vendor's **vendor group** determines the default terms of payment, posting profile, and sales tax behavior.
- Vendor accounts may be shared across legal entities or be company-specific.
- The default purchase currency is applied to new purchase orders.
