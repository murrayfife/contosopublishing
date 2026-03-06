# Bank Accounts

## Definition

Bank accounts represent the organization's **financial accounts held at banking institutions**. Each bank account record links a bank's routing and account details to a ledger main account for automatic posting of cash transactions. Bank accounts are used across cash management, payments, and bank reconciliation processes.

## D365 Form Reference

| Property | Value |
| -------- | ----- |
| Menu item | `BankAccountTableListPage` (Display) |
| Form name | `BankAccountTable` |
| Caption | Bank accounts |
| Navigation | Cash and bank management > Bank accounts > Bank accounts |
| URL | [https://mufifedemo46.operations.dynamics.com/?mi=BankAccountTableListPage&cmp=CPUB](https://mufifedemo46.operations.dynamics.com/?mi=BankAccountTableListPage&cmp=CPUB) |

## Structure

| Property | Description |
| -------- | ----------- |
| Bank account | Unique identifier for the bank account within the legal entity |
| Name | Descriptive name of the bank account |
| Bank account number | Account number at the banking institution |
| Routing number | Bank routing / transit number (ABA number in the US) |
| IBAN | International Bank Account Number (if applicable) |
| SWIFT code | SWIFT/BIC code for international transfers |
| Main account | Ledger main account linked for GL posting |
| Currency | Account currency |
| Bank name | Name of the banking institution |
| Bank group | Bank group classification |

## Scope

Bank accounts are **company-specific**. Each bank account belongs to exactly one legal entity and is linked to a main account in that entity's chart of accounts.

## Rules

- Each bank account must be linked to a **main account** in the chart of accounts for automatic posting.
- The bank account currency must match the currency of the linked main account.
- Bank accounts are used as default accounts on **methods of payment** for customer and vendor payment processing.
- Bank reconciliation matches bank statement lines against posted bank transactions to ensure the GL balance agrees with the bank statement balance.
