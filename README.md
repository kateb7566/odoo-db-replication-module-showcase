# Odoo Database Replication

**Configuration prototype** · Public project overview

A Python and Odoo configuration prototype for managing source and destination settings. Transfer remains a design goal.

## Design question

Operators need to distinguish an attempted synchronization from a verified copy.

## Intended workflow

This diagram describes the target behavior. Some stages still need implementation or verification.

```mermaid
flowchart TD
    A["Configure endpoints"] --> B
    B["Select records"] --> C
    C["Transfer"] --> D
    D["Verify result"]
```

## Proposed demonstration

Use disposable records and verify that a failed operation leaves the last confirmed success unchanged.

This showcase contains documentation only.
