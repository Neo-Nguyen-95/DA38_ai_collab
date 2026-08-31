# Product Requirements Document

## 1. Product summary

**Product:** [Project name]

[In one short paragraph, state what the product is, who it serves, and the
outcome it creates. Describe the problem, not the implementation.]

Primary capabilities:

- `[capability_code]`: [User-visible outcome.]
- `[capability_code]`: [User-visible outcome.]

## 2. Users and permissions

| Role | Purpose | Main permissions |
| --- | --- | --- |
| [Role] | [Why this role exists] | [Actions this role may perform] |
| [Role] | [Why this role exists] | [Actions this role may perform] |

State any default-deny rule, ownership boundary, or distinction between an
authenticated user and an authorized user.

## 3. Functional requirements

Use stable IDs in the form `FR-[AREA]-NNN`. Describe observable behavior and
put validation, authorization, idempotency, and failure behavior in the rules.
Avoid implementation details unless the product contract requires them.

### 3.1 [Capability area]

#### FR-[AREA]-001 — [Short requirement name]

[Actor] can [perform an observable action] so that [user or business outcome].

Rules:

- [Required input and validation rule.]
- [Authorization or ownership rule.]
- [Success behavior and durable outcome.]
- [Failure, retry, cancellation, or idempotency behavior.]
- [Boundary condition or important exception.]

Acceptance examples:

- Given [starting state], when [action], then [observable result].
- Given [invalid or exceptional state], when [action], then [safe rejection or recovery].

#### FR-[AREA]-002 — [Short requirement name]

[Requirement statement.]

Rules:

- [Rule.]
- [Rule.]

### 3.2 [Second capability area]

#### FR-[AREA]-001 — [Short requirement name]

[Requirement statement.]

Rules:

- [Rule.]
- [Rule.]

## 4. MVP scope

Group the included requirement IDs by capability. Do not redefine them here.

MVP: [Capability area]

- FR-[AREA]-001
- FR-[AREA]-002

MVP: [Capability area]

- FR-[AREA]-001

## 5. Out of scope

- [Explicitly excluded feature, user group, integration, or operational promise.]
- [Feature intentionally deferred beyond MVP.]
- [Behavior that users might reasonably assume is included but is not.]

## 6. Success criteria

| Measure | MVP target | How measured |
| --- | --- | --- |
| [User or system outcome] | [Threshold] | [Source or method] |
| [Quality or reliability outcome] | [Threshold] | [Source or method] |

## 7. Open product decisions

| Decision | Options or constraint | Owner | Due | Status |
| --- | --- | --- | --- | --- |
| [Question that changes product behavior] | [Known choices] | [Name/role] | [Date] | Open |

