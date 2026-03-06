# CPUB-OVERDUE

[← Back to Customer pools summary](../index.md)

| Property    | Value                                      |
| ----------- | ------------------------------------------ |
| Pool ID     | CPUB-OVERDUE                               |
| Name        | All Overdue 90+                            |
| Filter      | Balance aging > 90 days (all groups)       |
| Description | Cross-group escalation pool for AR manager review |

## Description

**CPUB-OVERDUE** is a cross-cutting customer pool that captures all Contoso Publishing customer accounts with balances aged over **90 days**, regardless of customer group. This pool is used by the AR manager for escalated review and intervention.

Unlike group-specific pools, **CPUB-OVERDUE** spans all customer groups (ACADEM, BOOKST, DIGPLT, LIBRAR, PRTSUB, PUBHSE, AUTHOR) to ensure no severely overdue accounts are missed during periodic reviews.

The **INTERCO** group is excluded — intercompany balances are settled through netting, not collections.
