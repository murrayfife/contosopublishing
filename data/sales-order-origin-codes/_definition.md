## Definition

Sales order origin codes identify the **channel or source** through which a sales order enters the system. They drive pricing logic, discount eligibility, and commission rules by distinguishing how an order was placed (e.g., direct sales rep, EDI, ecommerce, subscription agent).

## Structure

Each sales order origin code record contains the following properties.

| Property                  | Description                                                        |
| ------------------------- | ------------------------------------------------------------------ |
| Origin Code               | Unique code identifying the order source                           |
| Order Source               | Short label for the originating channel                            |
| Pricing Characteristics    | How pricing is determined for orders from this source              |
| Discount Characteristics   | Discount rules and eligibility for orders from this source         |

## Scope

Sales order origin codes are defined at the **company level**.

## Rules

- Every sales order should be assigned an origin code to enable accurate pricing, discount application, and reporting.
- Pricing and discount logic may differ by origin — for example, promotional discounts on the WEB channel do not stack with consortia pricing from CRM-L.
- Special pricing and volume discounts are generally mutually exclusive (not both applied to the same order).
- Origin codes support downstream analytics on order channel mix and revenue attribution.
