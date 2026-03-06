## Definition

Customers are **parties with whom the organization conducts sales transactions**. Each customer record is associated with a customer group that determines default behavior for payment terms, posting profiles, and sales processing.

## Structure

Each customer record documents the following standard data sections.

### Core properties

| Property         | Description                                         |
| ---------------- | --------------------------------------------------- |
| Account          | Unique customer account number                      |
| Name             | Customer display name                               |
| Customer Group   | Group classification (determines default behaviors) |
| Currency         | Default transaction currency                        |
| Terms of Payment | Payment terms (inherited from group or overridden)  |

### Address

| Property | Description                  |
| -------- | ---------------------------- |
| Street   | Street address               |
| City     | City                         |
| State    | State or province code       |
| ZIP Code | Postal / ZIP code            |
| Country  | Country / region code        |

## Scope

Customer records are **company-specific**. Each customer belongs to exactly one customer group. The group's default payment terms apply unless overridden at the customer level.

## Rules

- A customer's **customer group** determines the default terms of payment, posting profile, and sales tax behavior.
- The delivery address is used as the default ship-to address on sales orders.
- If no delivery address exists, the primary address is used.
