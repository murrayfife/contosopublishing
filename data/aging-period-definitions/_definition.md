## Definition

Aging period definitions specify the **time buckets** used to analyze **customer balances** by age on the **aging snapshot** and **collections list** pages.
Aging period definitions are company-specific data.
Aging period definitions are referenced by name.

## Structure

Each aging period definition contains the following properties.

| Property     | Description                                                          |
| ------------ | -------------------------------------------------------------------- |
| Definition   | Unique code identifying the aging period definition                  |
| Name         | Human-readable name for the definition                               |
| Aging Method | How the aging date is calculated (transaction date or due date)      |
| Periods      | List of period ranges that define the aging buckets (e.g., 0–30 days)|

Each period within the definition specifies a label, a start day, and an end day relative to the aging date.

## Scope

Aging period definitions are defined at the **company level** and are available only within the defining legal entity.

## Rules

- At least one aging period definition must exist before aging snapshots can be generated.
- Periods must be contiguous — the end of one period must equal the start of the next.
- The final period should be open-ended (e.g., 121+) to capture all remaining balances.
- Aging period definitions are assigned to collection letter sequences and customer posting profiles.
