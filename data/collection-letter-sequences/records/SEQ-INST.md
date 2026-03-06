# SEQ-INST

[← Back to Collection letter sequences summary](../index.md)

| Property    | Value                      |
| ----------- | -------------------------- |
| Sequence    | SEQ-INST                   |
| Name        | Institutional / Business   |
| Description | Graduated dunning for institutional and business customers |

### Levels

| Level | Name                | Days After Due | Fee    | Interest           | Description                                                       |
| ----- | ------------------- | -------------- | ------ | ------------------ | ----------------------------------------------------------------- |
| 1     | Friendly Reminder   | 15             | $0.00  | No                 | Courtesy reminder that invoice is past due                        |
| 2     | Second Notice       | 45             | $0.00  | No                 | Formal past-due notice; references original invoice               |
| 3     | Final Notice        | 75             | $25.00 | Yes (1.5% monthly) | Final notice before collections hold; interest begins accruing    |
| 4     | Collections Referral| 105            | $50.00 | Yes (1.5% monthly) | Account placed on hold; referred to collections team              |

## Description

**SEQ-INST** is the collection letter sequence for institutional and business customers at Contoso Publishing. It applies to customer groups **ACADEM**, **BOOKST**, **LIBRAR**, and **PUBHSE**.

The sequence uses a graduated approach — two courtesy notices before any fees or interest are charged. This reflects the longer accounts payable cycles typical of universities, libraries, and bookstores while still providing clear escalation milestones.

Interest is charged via [INT-STD](../../interest-codes/records/INT-STD.md) beginning at Level 3 (75 days overdue). Collection fees post to account **403120 – Collection fees**.
