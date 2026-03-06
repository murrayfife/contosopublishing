## Definition

Customer groups classify **customers** into **categories** for reporting, default settings, and processing.
Customer groups may be defined as system data or as company-specific data.
Customer groups are referenced by name.
## Structure

Customer groups contain, in order,  
* a customer group code,  
* a description,  
* default terms of payment.

The terms of payment define the default payment terms applied to customers in the group.
## Scope

System customer groups are available to all companies.
Company customer groups are available only within the defining company.
## Rules

When a customer is assigned to a group, the group's default terms of payment are applied unless overridden at the customer level.

If a company defines a local customer group with the same code as a system customer group, the local customer group takes precedence for that company.
