## Definition

Collection letter sequences define the **series of dunning letters** sent to customers with **overdue balances**, escalating in severity with each step.
Collection letter sequences are company-specific data.
Collection letter sequences are referenced by sequence ID.

## Structure

Each collection letter sequence contains the following properties.

| Property    | Description                                                             |
| ----------- | ----------------------------------------------------------------------- |
| Sequence    | Unique code identifying the collection letter sequence                  |
| Name        | Human-readable name for the sequence                                    |
| Description | Purpose and applicable customer groups                                  |
| Levels      | Ordered list of escalation steps, each with days, fees, and interest    |

Each level within the sequence specifies:

| Property          | Description                                                  |
| ----------------- | ------------------------------------------------------------ |
| Level             | Ordinal step number (1, 2, 3, …)                             |
| Name              | Label for the dunning notice at this level                   |
| Days After Due    | Number of days past the invoice due date to trigger this level|
| Fee               | Administrative fee charged at this level                     |
| Interest          | Whether interest begins accruing at this level               |
| Description       | Explanation of the action taken                              |

## Scope

Collection letter sequences are defined at the **company level** and are available only within the defining legal entity.

## Rules

- Levels must be defined in ascending order of days after the due date.
- Each successive level should represent an escalation in severity.
- A fee of $0.00 means no administrative charge is applied at that level.
- Interest, when enabled, accrues from the level's trigger date using the assigned interest code.
- Collection letter sequences are assigned to customers or customer groups via the customer posting profile.
