## Definition

Payment terms define when **payment** is **due after** an **invoice date**.
Payment terms may be defined as system data or as company-specific data.
Payment terms are referenced by name.
## Structure

Payment terms contain, in order,  
* a payment term name,  
* a number of days.

The number of days represents the count of calendar days after the invoice date.
## Scope

System payment terms are available to all companies.
Company payment terms are available only within the defining company.
## Rules

The due date of an invoice is the invoice date plus the number of days defined by the payment terms.

If a company defines a local payment term with the same name as a system payment term, the local payment term takes precedence for that company.

Payment terms must not be changed after they are used by an invoice.

If payment terms are incorrect, a new payment term must be defined.
