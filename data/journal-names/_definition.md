# Journal Names

## Definition

Journal names define **reusable journal templates** used throughout Dynamics 365 Finance for posting financial and operational transactions. Each journal name specifies a journal type, a voucher number sequence, and default posting behavior. Users select a journal name when creating a new journal to inherit its configuration.

## D365 Form Reference

| Property | Value |
| -------- | ----- |
| Menu item | `LedgerJournalSetup` (Display) |
| Form name | `LedgerJournalSetup` |
| Caption | Journal names |
| Navigation | General ledger > Journal setup > Journal names |
| URL | [https://mufifedemo46.operations.dynamics.com/?mi=LedgerJournalSetup&cmp=CPUB](https://mufifedemo46.operations.dynamics.com/?mi=LedgerJournalSetup&cmp=CPUB) |

## Structure

| Property | Description |
| -------- | ----------- |
| Name | Unique identifier for the journal name within the legal entity |
| Description | Human-readable name describing the journal's purpose |
| Journal type | Determines which subledger or module the journal posts to (e.g., Daily, Customer payment, Vendor disbursement) |
| Number sequence code | Number sequence used to generate voucher numbers for this journal |
| New voucher | Controls when a new voucher number is assigned (In connection with balance, Manual, One voucher number only) |

## Scope

Journal names are **company-specific**. Each legal entity defines its own set of journal names with its own number sequences.

## Rules

- Every journal name must have a **number sequence code** assigned (unless the voucher allocation is set to Manual, which is uncommon in practice).
- The **journal type** determines which account types and posting layers are available when entering journal lines.
- Multiple journal names can share the same journal type but should use different number sequences for traceability.
- The **New voucher** setting controls voucher allocation:
  - *In connection with balance* — a new voucher is assigned each time the journal balance reaches zero, grouping related debits and credits.
  - *Manual* — the user manually enters or selects a voucher number.
  - *One voucher number only* — a single voucher is used for the entire journal.
- Journal names should follow a consistent naming convention across companies to simplify cross-company reporting and training.
