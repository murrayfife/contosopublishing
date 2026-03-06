# Contoso Publishing item model groups

[← Back to Item model groups summary](../../data/item-model-groups/index.md)

Contoso Publishing uses the following item model groups from the global configuration:

| Item Model Group | Usage |
| ---------------- | ----- |
| [FIFO](../../data/item-model-groups/records/FIFO.md) | Physical books, journals (stocked, First In First Out) |
| [MWA](../../data/item-model-groups/records/MWA.md) | Print materials and supplies (stocked, weighted average) |
| [EXP](../../data/item-model-groups/records/EXP.md) | E-books, digital content, services, royalties (non-stocked, expensed) |

### Assignment logic

- **Physical publications** (BOOKS, JOURNL printed editions) → **FIFO** — inventory is valued at the cost of the oldest stock.
- **Raw materials** (PRNTMT — paper, ink, binding) → **MWA** — costs are averaged across receipts.
- **Digital publications** (EBOOKS, ARTICL, DIGCON) → **EXP** — no physical inventory; expensed at receipt.
- **Services** (editorial, design) → **EXP** — non-stocked; expensed at invoice.
- **Royalties** (ROYALT) → **EXP** — accrued as a cost against revenue; not physically stocked.
