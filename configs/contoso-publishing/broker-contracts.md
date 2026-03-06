# Contoso Publishing — Broker Contracts

[← Back to Contoso Publishing](index.md) · [← Back to Broker Contracts](../../data/broker-contracts/index.md)

**Legal Entity:** CPUB
**Total Contracts:** 6
**Total Broker Vendors:** 6

## Overview

Contoso Publishing uses broker contracts to manage commission payments to external sales channel intermediaries who facilitate the sale and distribution of publication products. Broker contracts are modeled as "Vendor Rebate" agreements in the D365 Vendor rebates and royalties module, sharing the same MCRRoyaltyTable form as author royalty agreements but with distinct agreement type and financial posting rules.

Each broker contract aligns to a specific sales channel (identified by Sales Order Origin Code), ensuring that commissions are only paid on revenue originating through the broker's designated channel.

## Broker Contracts

| Contract | Broker | Channel | Products | Rate | Cumulation |
| -------- | ------ | ------- | -------- | ---- | ---------- |
| [BC10001](../../data/broker-contracts/records/BC10001.md) | Scholarly Access Solutions | SAGN | Journals | 5% | Quarterly |
| [BC10002](../../data/broker-contracts/records/BC10002.md) | PageForward Distribution | EDI | Print books | 15–20% | Monthly |
| [BC10003](../../data/broker-contracts/records/BC10003.md) | Global Rights Exchange | LICS | All titles (rights) | 10–15% | Quarterly |
| [BC10004](../../data/broker-contracts/records/BC10004.md) | DigiShelf Partners | EBKP | E-books & digital | 12% | Monthly |
| [BC10005](../../data/broker-contracts/records/BC10005.md) | Campus Connect Sales Group | DRCT | Textbooks | 8% | Quarterly |
| [BC10006](../../data/broker-contracts/records/BC10006.md) | LibraryNet Consortia Services | CRML | Journals & digital | 6% | Quarterly |

## Broker Vendors

| Account | Name | Currency | Terms |
| ------- | ---- | -------- | ----- |
| [200050](../../data/vendors/records/BRKAGT/200050.md) | Scholarly Access Solutions, Inc. | USD | NET30 |
| [200051](../../data/vendors/records/BRKAGT/200051.md) | PageForward Distribution, Inc. | USD | NET30 |
| [200052](../../data/vendors/records/BRKAGT/200052.md) | Global Rights Exchange, LLC | USD | NET30 |
| [200053](../../data/vendors/records/BRKAGT/200053.md) | DigiShelf Partners, LLC | USD | NET15 |
| [200054](../../data/vendors/records/BRKAGT/200054.md) | Campus Connect Sales Group | USD | NET30 |
| [200055](../../data/vendors/records/BRKAGT/200055.md) | LibraryNet Consortia Services | USD | NET30 |

## Financial Posting

| Account | Name | Purpose |
| ------- | ---- | ------- |
| 602150 | Commission expense | Broker commission cost recognition |
| 211500 | Commissions payable | Accrued broker commission liability |
| 131400 | Prepaid Commissions | Advance payments to brokers |
| 130610 | Accrued Vendor Rebates Receivable | System-generated rebate receivable |

## Commission Service Items

| Item | Product Name | Commission Group |
| ---- | ------------ | ---------------- |
| [BRK10010](../../data/released-products/records/PUBLISH/BRK/BRK10010.md) | Print Book Broker Commission | PRNTBK |
| [BRK10020](../../data/released-products/records/PUBLISH/BRK/BRK10020.md) | E-Book Broker Commission | DIGBKS |
| [BRK10030](../../data/released-products/records/PUBLISH/BRK/BRK10030.md) | Journal Subscription Broker Commission | JRNLPD |
| [BRK10040](../../data/released-products/records/PUBLISH/BRK/BRK10040.md) | Rights & Licensing Broker Commission | ARTCLS |
