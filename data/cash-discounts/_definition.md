## Definition

Cash discounts define a **percentage discount** offered for **early payment** within a specified number of days.
Cash discounts may be defined as system data or as company-specific data.
Cash discounts are referenced by code.
## Structure

Cash discounts contain, in order,  
* a cash discount code,  
* a description,  
* a number of days,  
* a discount percentage,  
* a payment method (Net, Current month, etc.).

The number of days represents the window within which payment must be made to qualify for the discount.
## Scope

System cash discounts are available to all companies.
Company cash discounts are available only within the defining company.
## Rules

If payment is made within the specified number of days, the discount percentage is applied to the invoiced amount.

Cash discounts can be chained using a next discount code, allowing tiered discounts that decrease as the payment window extends.

If a company defines a local cash discount with the same code as a system cash discount, the local cash discount takes precedence for that company.
