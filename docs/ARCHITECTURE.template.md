# System Architecture

## 1. Purpose and architecture principles

This document defines the system structure, module boundaries, runtime
interactions, integrations, persistence strategy, and deployment architecture.

Product requirements are defined in `PRD.md`. Persistent data structures and
integrity rules are defined in `DATA_MODEL.md`.

The application uses a [modular monolith / service-oriented / event-driven / other]
architecture because [brief reason tied to scale, team, deployment, and risk].

### Architecture principles

- [Separation-of-concerns rule.]
- [Dependency-direction rule.]
- [Authorization or trust-boundary rule.]
- [Transaction and consistency rule.]
- [External-call or resilience rule.]
- [Observability or operability rule.]

### Transaction and consistency principles

For each business operation that spans multiple writes, state:

- what must commit atomically;
- which uniqueness or idempotency key prevents duplicate effects;
- when locks or conditional updates are required;
- which external calls happen outside database transactions;
- how success, failure, cancellation, retry, and stale work are finalized.

[Describe the project-specific transaction lifecycle here.]

## 2. System context

```mermaid
flowchart LR
    User["[User or external actor]"] --> UI["[Client / UI]"]
    UI --> App["[Application]"]
    App --> DB["[Primary datastore]"]
    App --> External["[External service]"]
```

| Actor/system | Relationship | Trust or data boundary |
| --- | --- | --- |
| [Actor] | [How it interacts] | [Authentication, sensitive data, ownership] |
| [External system] | [Data exchanged] | [Failure and trust assumptions] |

## 3. Application modules

| Module | Responsibility | Must not | Related requirements |
| --- | --- | --- | --- |
| [Module] | [One cohesive responsibility] | [Forbidden coupling] | FR-[AREA]-NNN |
| [Module] | [One cohesive responsibility] | [Forbidden coupling] | FR-[AREA]-NNN |

Dependency direction:

```text
[UI/adapters] -> [application services] -> [domain/tool modules]
                           |
                           v
                    [persistence ports]

[integration adapters] implement ports owned by inner layers
```

## 4. Key runtime flows

Create one sequence diagram for each high-risk or cross-boundary workflow.

### 4.1 [Workflow name]

```mermaid
sequenceDiagram
    actor User
    participant UI as [UI]
    participant Service as [Application service]
    participant DB as [Database]
    participant External as [External system]

    User->>UI: [Action]
    UI->>Service: [Validated request + request key]
    Service->>DB: [Authorize and record work]
    DB-->>Service: [Committed state]
    Service->>External: [External call outside transaction]
    alt Success
        External-->>Service: [Valid response]
        Service->>DB: [Persist result and final state]
        Service-->>UI: [Result]
    else Failure or cancellation
        External-->>Service: [Error or interruption]
        Service->>DB: [Compensate and finalize]
        Service-->>UI: [Safe failure state]
    end
```

Document concurrency, duplicate-request, timeout, and partial-failure behavior
below the diagram when applicable.

## 5. Technology and deployment

| Layer | Technology | Responsibility | Decision reason |
| --- | --- | --- | --- |
| UI | [Technology] | [Responsibility] | [Why it fits] |
| Application | [Technology] | [Responsibility] | [Why it fits] |
| Persistence | [Technology] | [Responsibility] | [Why it fits] |
| Migrations | [Technology] | [Responsibility] | [Why it fits] |
| Integrations | [Technology] | [Responsibility] | [Why it fits] |
| Deployment | [Technology] | [Responsibility] | [Why it fits] |

```mermaid
flowchart TB
    Client["[Client]"] --> Edge["[DNS / proxy / access layer]"]
    Edge --> App["[Application runtime]"]
    App --> DB["[Database]"]
    App --> Provider["[External provider]"]
    Backup["[Off-volume backup]"] -.-> DB
```

Environment boundaries:

| Environment | Purpose | Data policy | Exposure | Deployment source |
| --- | --- | --- | --- | --- |
| Local | Development | [Synthetic/local] | [Local only] | Working tree |
| Staging | Release validation | [Policy] | [Restricted] | Immutable tag/SHA |
| Production | User workload | [Policy] | [Public/restricted] | Immutable tag/SHA |

## 6. Codebase structure

| Path | Responsibility |
| --- | --- |
| `[path]/` | [What belongs here] |
| `[path]/` | [What belongs here] |

## 7. Security and secrets

- [Authentication and session model.]
- [Authorization enforcement point.]
- [Secret source, rotation, and non-commit rule.]
- [Sensitive-data handling and logging exclusions.]
- [Untrusted-input isolation or validation boundary.]

## 8. Reliability and operations

- Health checks: [What proves readiness and liveness.]
- Logging: [Format, destination, redaction, retention.]
- Metrics/alerts: [Signals and actionable thresholds.]
- Backups/restores: [Schedule, destination, retention, restore test.]
- Rollback: [Application and schema rollback strategy.]
- Recovery: [How stale or interrupted operations are reconciled.]

## 9. Architecture decisions and open risks

| Item | Decision or risk | Rationale/impact | Follow-up |
| --- | --- | --- | --- |
| ADR-[NNN] | [Decision] | [Why] | [None or action] |
| RISK-[NNN] | [Risk] | [Impact] | [Mitigation/owner] |

