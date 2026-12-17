# Odoo Database Replication

**Configuration prototype** · Public project overview

A Python and Odoo configuration prototype for managing source and destination settings. Transfer remains a design goal.

## What does “last synchronized” mean?

An operator starts a copy at 10:15. The target accepts a connection and receives most of the records. Verification then finds a missing row. Should the dashboard replace yesterday’s successful timestamp with 10:15?

The proposed answer is to record the attempt immediately and advance the success timestamp only after verification. The current project covers configuration. Transfer, reconciliation and recovery below are design work.

## Proposed synchronization lifecycle

```mermaid
stateDiagram-v2
    [*] --> Configured
    Configured --> Validating: Start attempt
    Validating --> Blocked: Invalid configuration
    Validating --> Copying: Checks pass
    Copying --> Failed: Transfer interrupted
    Copying --> Verifying: Transfer ends
    Verifying --> Incomplete: Differences found
    Verifying --> Verified: Scope matches
    Incomplete --> Validating: Retry
    Failed --> Validating: Retry
    Blocked --> Configured: Correct settings
    Verified --> Configured: Record success
```

## A worked reconciliation example

Use three fictional source records and a disposable target. The target contains the same number of rows as the source.

| Record ID | Source revision | Target revision | Comparison |
| --- | --- | --- | --- |
| 41 | 3 | 3 | Match |
| 42 | 8 | 7 | Stale |
| 43 | 1 | Missing | Absent from target |
| 44 | Missing | 1 | Unexpected target record |

A count check reports three rows on both sides. Comparing identifiers and revisions exposes three differences. Even matching revisions would require an agreed definition of content equality if either side can edit a record independently.

## Operator-facing decisions

**Separate attempt and success times.** Keep the previous verified timestamp visible alongside the latest attempt, its outcome and the unresolved differences. A failed retry should leave the last verified result intact.

**Define the comparison scope.** Record which dataset and source snapshot the run represents. Otherwise a legitimate source change during the copy can appear as a transfer error.

**Treat unexpected rows cautiously.** Record 44 could be a target-only business record. The proposed first version reports it for review and leaves it in place. Automatic deletion requires a separate ownership policy.

**Keep verification proportionate.** A complete comparison is practical for a small controlled dataset. A larger deployment would need a plan for partitioning work and bounding the load on both systems.

## First demonstration

1. Configure disposable source and target datasets with no production credentials or customer information.
2. Start from the table above and show that a count-only check misses the differences.
3. Correct the stale and missing records. Classify the target-only row according to a documented rule.
4. Repeat the operation and verify that no duplicate records appear.
5. Interrupt a subsequent attempt and verify that the last confirmed success remains unchanged.

A transfer engine should earn a success indicator by producing evidence that an operator can inspect.

---

[More projects by Fateh Lebbier](https://github.com/kateb7566) · Documentation only
