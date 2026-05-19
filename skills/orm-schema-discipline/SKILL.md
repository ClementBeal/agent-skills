---
name: orm-schema-discipline
description: Design, review, and implement ORM schema changes with strict governance. Use when creating or modifying models, migrations, tables, columns, indexes, or constraints in any ORM stack. Enforce mandatory schema documentation, KISS modeling, explicit user approval before structural schema changes, and performance-aware data type and ID-family decisions.
---

# ORM Schema Discipline

## Execution Contract

Treat schema changes as high-impact decisions.
Minimize structure while preserving clarity and future evolution.
Require documentation and explicit user validation before adding tables or columns.

## Mandatory Documentation Rules

For each new table:
- Document its objective with as much detail as necessary for long-term maintenance.
- Document the business context and concrete use cases.
- Document main lifecycle and ownership boundary.
- Document why the table must exist instead of extending an existing one.
- Document important invariants and integrity expectations.

For each new column:
- Document its business objective.
- Document allowed values and nullability rationale.
- Document whether it is query-critical, integrity-critical, or informational.
- Document write/read frequency and expected cardinality when relevant.
- Document migration/backfill expectations when relevant.

Do not force one-line explanations.
Prefer complete explanations over short summaries when the schema decision is non-trivial.

Document where it belongs:
- ORM model field comment/docstring where supported.
- Migration comment where supported.
- Central schema reference in project docs when comments are not supported.

Minimum template for documentation:

```text
Entity: <table or column name>
Objective:
- <what it exists for>

Business context:
- <who/what uses it and why>

Constraints:
- <nullability, uniqueness, FK, invariants>

Operational notes:
- <query patterns, expected volume/cardinality, retention>

Alternatives:
- <what was considered and why rejected>
```

## KISS Modeling Rules

Default to the simplest schema that satisfies current requirements.
Avoid speculative columns for hypothetical future use.
Avoid creating new tables when a focused extension of an existing table is enough.

Before adding structure, prove necessity with one of:
- clear query requirement,
- clear integrity constraint,
- clear lifecycle separation.

## Approval Gate (Mandatory Before Structural Change)

Before creating or altering tables/columns, present a short proposal and wait for user approval.
Do not apply structural migrations until approval is explicit.

Proposal format:

```text
Schema Proposal
Change:
- <new table/column/index/constraint>

Why:
- <objective and problem solved>

Alternatives considered:
- <option A and why rejected>
- <option B and why rejected>

Data type choice:
- <type> because <performance/storage/query reason>

Impact:
- Read path: <impact>
- Write path: <impact>
- Migration risk: <risk and mitigation>
```

## Data Type Performance Rules

Choose types for correctness first, then storage and index efficiency.
Prefer compact representations when semantics permit.

Example rule:
- File hash values should be stored in binary form when supported (`BYTEA`, `BLOB`, fixed binary), not hex strings, to reduce storage and index size.

For each type decision, document:
- expected value range,
- indexing needs,
- sort/filter pattern,
- encoding format.

## ID Strategy Rules

Choose ID family by exposure model:
- Use UUID-family IDs when entities are externally exposed and predictable sequential IDs increase enumeration risk.
- Use integer ID-family when entities are internal-only and performance/storage simplicity is the priority.

If using UUIDs, document generation strategy and index considerations.
If using integers, document why enumeration risk is acceptable in this context.

## ORM Pitfalls Guardrails

Review these pitfalls before delivery:
- Avoid N+1 queries on list/detail pages; use eager loading or batch loading when required.
- Avoid uncontrolled lazy loading in hot paths; make loading strategy explicit.
- Review cascade behaviors (`delete`, `update`, orphan removal) and avoid accidental mass mutations.
- Review ORM-generated defaults (nullability, string length, enum mapping, timestamps) and override when they do not match the schema contract.
- Prevent implicit type coercions that can degrade index usage or query plans.
- Keep transaction boundaries explicit for multi-step writes that must remain atomic.

When one of these tradeoffs is accepted intentionally, document:
- the risk,
- why it is acceptable,
- how to monitor regressions.

## Implementation Workflow

1. Inspect current schema and existing model/table before proposing additions.
2. Draft minimal schema proposal with objective and alternatives.
3. Present proposal to user and request explicit approval.
4. Implement migration and model updates only after approval.
5. Add table/column documentation alongside the change.
6. Verify type and ID choices against query and exposure patterns.
7. Summarize impact and migration rollback considerations.

## Delivery Checklist

- Every new table has sufficient maintenance-level documentation (not one-liners).
- Every new column has sufficient maintenance-level documentation (not one-liners).
- Schema remains KISS, with no speculative structure.
- User approval was obtained before structural migration changes.
- Type choices are justified for performance and efficiency.
- ID family decision (UUID vs integer) is justified by exposure model.
- ORM pitfalls were reviewed (N+1, lazy loading, cascades, implicit defaults).
