## Definition

Vendor groups classify vendors into categories that share common default settings for payment terms, posting profiles, and tax configuration.

## Structure

Each vendor group record contains the following properties.

| Property         | Description                                                 |
| ---------------- | ----------------------------------------------------------- |
| Vendor Group     | Unique code identifying the vendor group                    |
| Description      | Human-readable description of the group                     |
| Terms of Payment | Default payment terms applied to vendors in this group      |

## Scope

Vendor groups are defined at the **system level** and are available to all legal entities (companies). A vendor group's default payment terms are applied unless overridden at the individual vendor level.

## Rules

- A vendor group's **default payment terms** are applied to new vendors when they are assigned to the group.
- If a company-specific vendor group has the same code as a system group, the company group takes precedence within that company.
