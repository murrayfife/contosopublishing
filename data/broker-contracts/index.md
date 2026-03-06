# Broker Contracts

[← Back to Index](../../index.md)

This section defines the broker commission contracts for Contoso Publishing (CPUB).

- [Definition](./_definition.md) — structure and rules for broker contract records

## Summary

- **6 active contracts** — one per broker agent
- **16 journal subscription commission lines** (BRK10030 — % of subscription revenue)
- **21 e-book/digital commission lines** (BRK10020 — % of digital sales revenue)
- **19 print book commission lines** (BRK10010 — % of wholesale/net sales)
- **2 rights & licensing commission tiers** (BRK10040 — % of licensing revenue)

## Records

| Contract ID | Vendor | Broker Name | Channel | Commission Item | Rate | Cumulation |
| ----------- | ------ | ----------- | ------- | --------------- | ---- | ---------- |
| [BC10001](records/BC10001.md) | [200050](../vendors/records/BRKAGT/200050.md) | Scholarly Access Solutions | [SAGN](../sales-order-origin-codes/records/SAGN.md) | BRK10030 | 5% | Quarterly |
| [BC10002](records/BC10002.md) | [200051](../vendors/records/BRKAGT/200051.md) | PageForward Distribution | [EDI](../sales-order-origin-codes/records/EDI.md) | BRK10010 | 15–20% | Monthly |
| [BC10003](records/BC10003.md) | [200052](../vendors/records/BRKAGT/200052.md) | Global Rights Exchange | [LICS](../sales-order-origin-codes/records/LICS.md) | BRK10040 | 10–15% | Quarterly |
| [BC10004](records/BC10004.md) | [200053](../vendors/records/BRKAGT/200053.md) | DigiShelf Partners | [EBKP](../sales-order-origin-codes/records/EBKP.md) | BRK10020 | 12% | Monthly |
| [BC10005](records/BC10005.md) | [200054](../vendors/records/BRKAGT/200054.md) | Campus Connect Sales Group | [DRCT](../sales-order-origin-codes/records/DRCT.md) | BRK10010/BRK10020 | 8% | Quarterly |
| [BC10006](records/BC10006.md) | [200055](../vendors/records/BRKAGT/200055.md) | LibraryNet Consortia Services | [CRML](../sales-order-origin-codes/records/CRML.md) | BRK10030/BRK10020 | 6% | Quarterly |

## Commission Service Items

| Item | Product Name | Commission Group |
| ---- | ------------ | ---------------- |
| [BRK10010](../released-products/records/PUBLISH/BRK/BRK10010.md) | Print Book Broker Commission | [PRNTBK](../commission-groups/records/PRNTBK.md) |
| [BRK10020](../released-products/records/PUBLISH/BRK/BRK10020.md) | E-Book Broker Commission | [DIGBKS](../commission-groups/records/DIGBKS.md) |
| [BRK10030](../released-products/records/PUBLISH/BRK/BRK10030.md) | Journal Subscription Broker Commission | [JRNLPD](../commission-groups/records/JRNLPD.md) |
| [BRK10040](../released-products/records/PUBLISH/BRK/BRK10040.md) | Rights & Licensing Broker Commission | [ARTCLS](../commission-groups/records/ARTCLS.md) |

## Company Configuration

- [Contoso Publishing](../../configs/contoso-publishing/broker-contracts.md)
