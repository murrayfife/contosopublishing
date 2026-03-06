## Definition

Interest codes define the **interest rate** and **calculation rules** applied to **overdue customer balances** when interest charges are generated.
Interest codes are company-specific data.
Interest codes are referenced by code.

## Structure

Each interest code contains the following properties.

| Property        | Description                                                        |
| --------------- | ------------------------------------------------------------------ |
| Interest Code   | Unique code identifying the interest rate configuration            |
| Name            | Human-readable name for the interest code                          |
| Rate            | Interest rate (e.g., 1.5% per month)                               |
| Basis           | Calculation period — monthly, daily, or annually                   |
| Grace Days      | Number of days after the due date before interest begins accruing  |
| Minimum Amount  | Minimum interest charge per calculation period                     |
| Revenue Account | Main account where interest income is posted                       |

## Scope

Interest codes are defined at the **company level** and are available only within the defining legal entity.

## Rules

- Interest is calculated only on balances that have exceeded the grace period.
- If the calculated interest is below the minimum amount, the minimum is charged instead.
- Interest codes are assigned to customers or customer groups via the customer posting profile.
- Interest revenue is posted to the specified revenue account (typically an Other Income account).
