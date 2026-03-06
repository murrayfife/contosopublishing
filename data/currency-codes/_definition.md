## Definition

Currency codes define the **ISO standard currencies** available for use in financial transactions, pricing, and reporting.
Each currency is identified by a three-letter ISO 4217 code and has a descriptive name.

## Structure

Currency codes contain, in order,
* a currency code (ISO 4217),
* a name,
* a symbol (optional).

Additionally, currencies may have:
* rounding rules for general, sales order, purchase order, and price contexts,
* rounding methods (Normal, Downward, Rounding-up),
* a reference currency for triangulation flag,
* a conversion flag for the online currency conversion tool.

## Scope

Currency codes are shared across all companies.
Exchange rates are maintained separately per currency pair.

## Rules

Each currency must have a unique three-letter ISO 4217 code.

One currency may be designated as the reference currency for triangulation (typically EUR).

Rounding rules control how amounts are rounded in different transaction contexts.
