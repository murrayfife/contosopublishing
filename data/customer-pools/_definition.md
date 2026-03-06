## Definition

Customer pools define **filtered groups of customers** used in the **collections workspace** to organize and prioritize accounts receivable follow-up activities.
Customer pools are company-specific data.
Customer pools are referenced by pool ID.

## Structure

Each customer pool contains the following properties.

| Property    | Description                                                          |
| ----------- | -------------------------------------------------------------------- |
| Pool ID     | Unique code identifying the customer pool                            |
| Name        | Human-readable name for the pool                                     |
| Filter      | Criteria used to select customers into the pool (e.g., customer group, aging balance) |
| Description | Explanation of the pool's purpose and the types of accounts included |

## Scope

Customer pools are defined at the **company level** and are available only within the defining legal entity.

## Rules

- A customer can appear in multiple pools if they match the filter criteria.
- Pools are used in the collections workspace to focus collection agent activities.
- Cross-cutting pools (e.g., all accounts over 90 days) can span multiple customer groups.
- Pool filters should be designed to avoid excessive overlap while ensuring no overdue accounts are missed.
