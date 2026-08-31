# Data Model

## 1. Entity relationship overview

Use singular entity names and show cardinality. Include only persisted entities.

```mermaid
erDiagram
    ACCOUNT ||--o{ WORK_ITEM : owns
    WORK_ITEM ||--o{ AUDIT_EVENT : records

    ACCOUNT {
        uuid id PK
        citext email UK
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    WORK_ITEM {
        uuid id PK
        uuid account_id FK
        uuid request_key
        varchar status
        jsonb result_payload "nullable"
        timestamptz created_at
        timestamptz finished_at "nullable"
    }

    AUDIT_EVENT {
        uuid id PK
        uuid work_item_id FK
        varchar event_type
        timestamptz created_at
    }
```

Replace the example entities and attributes with the project model.

## 2. Table definitions

### `ENTITY_NAME`

**Purpose:** [One sentence describing why this entity is persisted.]

| Column | Type | Rules |
| --- | --- | --- |
| `id` | `uuid` | PK |
| `[foreign_id]` | `uuid` | Required, FK → `OTHER_ENTITY.id` |
| `[natural_key]` | `varchar` | Required, unique [or unique with another column] |
| `status` | `varchar` | Required, allowed values: [list or controlled value name] |
| `[payload]` | `jsonb` | [Nullability and shape/version rule] |
| `created_at` | `timestamptz` | Required |
| `updated_at` | `timestamptz` | Required |

Repeat this section for every entity. Record database-enforced checks, unique
constraints, foreign-key delete behavior, defaults, and nullability—not only
application validation.

## 3. Controlled values

### `[controlled_value_name]`

| Value | Meaning | Allowed transitions or conditions |
| --- | --- | --- |
| `[value]` | [Meaning] | [When allowed] |
| `[value]` | [Meaning] | [When allowed] |

Prefer a check constraint or database enum when invalid values must never be
stored. Document migration implications if values are expected to change often.

## 4. Data integrity rules

Organize invariants by business concept. These should support PRD rules and
identify which layer enforces each invariant.

### [Entity or concept]

- [Cardinality rule: each X has exactly/at most one Y.]
- [Uniqueness rule and exact column set.]
- [Referential-integrity and deletion behavior.]
- [Range, sign, or nullability rule.]
- [State-transition rule.]
- [Cross-row or cross-table invariant.]
- [Atomicity requirement for related writes.]
- [Idempotency rule and key.]

### Audit and history

- [Which records are immutable or append-only.]
- [Which historical records must prevent hard deletion.]
- [Who/what/when metadata required for changes.]

## 5. Indexes and query patterns

| Query pattern | Index/constraint | Reason |
| --- | --- | --- |
| Lookup by `[columns]` | `[index name or definition]` | [Latency or uniqueness need] |
| List by `[columns]` ordered by `[column]` | `[index]` | [Expected access pattern] |

## 6. Retention, privacy, and ownership

| Data | Owner | Classification | Retention/deletion rule |
| --- | --- | --- | --- |
| [Entity or fields] | [User/organization/system] | [Public/internal/sensitive] | [Rule] |

## 7. Migration notes

- Initial migration: [Scope and seed data.]
- Backward compatibility: [Expand/migrate/contract approach.]
- Large-table changes: [Online migration or batching needs.]
- Rollback limitations: [Irreversible transformations or restore requirement.]

