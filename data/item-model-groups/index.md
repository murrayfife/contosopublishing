# Item Model Groups

[← Back to Index](../../index.md)

This section defines the item model groups used across the system.

- [Definition](./_definition.md) — structure and rules for item model groups records

## Records

| Item Model Group | Name | Inventory Model | Stocked | Post Physical | Post Financial | Neg. Physical | Deferred Revenue |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [EXP](records/EXP.md) | Expense Products | FIFO | No | No | No | No | No |
| [FIFO](records/FIFO.md) | First In, First Out | FIFO | Yes | Yes | Yes | No | No |
| [MWA](records/MWA.md) | Moving Weighted Average | Weighted avg. | Yes | Yes | Yes | Yes | No |
