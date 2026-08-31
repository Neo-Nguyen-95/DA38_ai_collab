# MVP implementation plan

## 1. MVP completion checklist

Copy the PRD's MVP outcomes into observable end-to-end checks. The MVP is done
only when every item is demonstrated in the intended deployment environment.

- [Primary user] can [complete primary outcome].
- [Privileged user] can [perform required administration].
- Unauthorized or invalid operations are rejected safely.
- Duplicate or retried operations do not create duplicate effects.
- Failure and cancellation leave persistent state consistent.
- Critical results are stored and can be retrieved.
- The application runs in [local/staging/production target].

## 2. Delivery principles

- Build risky shared lifecycle behavior with a fake or narrow vertical slice first.
- Add database constraints before relying on application behavior.
- Keep external calls outside database transactions.
- Add tests in the same milestone as the behavior they prove.
- Treat deployment, backup, rollback, and monitoring as product work.
- Record verified completion in `AGENT.md`; do not mark intended work complete.

## 3. Establish the repository structure

Target structure:

```text
[project-name]/
├── [application entry point]
├── [UI or API adapters]/
├── [application services]/
├── [domain or feature modules]/
├── [external integrations]/
├── [database and repositories]/
├── migrations/
├── scripts/
├── tests/
│   ├── unit/
│   └── integration/
├── docs/
├── [dependency manifest and lockfile]
├── [container/deployment files]
└── README.md
```

Completion evidence:

- [Import/compile/smoke command passes.]
- [Architecture paths match the actual tree.]

## 4. Define stable contracts and a placeholder

- Define input/output contracts for the first core capability.
- Create a fake or placeholder implementation behind the intended interface.
- Keep authentication, authorization, persistence, UI, billing, and idempotency
  outside feature-specific code unless the architecture explicitly assigns them there.
- Add contract tests.

Completion evidence:

- [Test command and expected result.]

## 5. Add dependency and configuration management

- Commit one dependency manifest and lockfile.
- Read configuration from environment variables or the approved secret store.
- Commit an example environment file with safe placeholder values.
- Fail startup when required production configuration is absent.
- Ensure secrets are excluded from source control and images.

## 6. Implement the schema and persistence layer

- Create migrations for the entities in `DATA_MODEL.md`.
- Enforce uniqueness, foreign keys, controlled values, ranges, and state rules in
  the database where practical.
- Implement repositories without commit ownership or business workflows.
- Implement a unit-of-work/transaction boundary owned by application services.
- Seed only stable reference data; never seed credentials.

Completion evidence:

- Upgrade from an empty database succeeds.
- Schema drift check passes.
- Constraint and rollback tests pass on the production database engine.

## 7. Implement identity and authorization

- [Authentication/session tasks.]
- [Role/permission/ownership checks.]
- Revalidate sensitive authorization inside the mutation transaction.
- Provide a secure bootstrap procedure for the first administrator if needed.

## 8. Implement administration and core workflows

For each workflow, define the ordered implementation tasks and proof:

### 8.1 [Workflow]

1. [Validate input and actor.]
2. [Perform atomic state change.]
3. [Record auditable outcome.]
4. [Handle duplicate, failure, cancellation, and concurrency cases.]
5. [Expose through UI/API after the service is tested.]

Completion evidence:

- [Unit tests.]
- [Database integration tests.]
- [UI/API test or smoke test.]

## 9. Integrate external systems

- Define an internal port/interface before importing provider-specific code.
- Inject configuration and clients.
- Validate and normalize provider responses at the boundary.
- Set explicit timeouts and classify retryable versus terminal failures.
- Make writes idempotent or require explicit reconciliation when the remote
  outcome can be ambiguous.
- Use fakes for deterministic tests and a separate safe-environment smoke test.

## 10. Build the UI or API surface

Recommended order:

1. Authentication and session handling.
2. Required administration.
3. Primary user workflow.
4. Processing, success, empty, failure, and cancellation states.
5. Existing-result behavior for duplicate requests.
6. Accessibility and destructive-action confirmation.

## 11. Automated verification

At minimum, test:

- Authentication success, failure, and inactive/disabled state.
- Authorization and ownership boundaries.
- Atomic creation/update and forced rollback.
- Successful core workflow.
- Failure/cancellation compensation.
- Duplicate request behavior.
- Concurrent mutation attempts.
- Database constraints and state transitions.
- External adapter input/output behavior.
- End-to-end happy path in the real deployment shape.

## 12. Container and environment strategy

- Separate shared, development, and production configuration.
- Use immutable production images identified by commit SHA.
- Run as a non-root user with health checks and bounded resources.
- Keep databases and internal services off public host ports.
- Use unique project, network, volume, and service names.
- Keep persistent data outside replaceable application containers.

## 13. Release, deployment, and operations

For every release:

1. Merge reviewed, tested code.
2. Record an immutable tag or commit SHA.
3. Back up persistent data and verify the backup artifact.
4. Apply migrations explicitly.
5. Deploy only the intended project and image.
6. Check health, logs, and key metrics.
7. Run a safe end-to-end smoke test.
8. Record the deployed version and evidence.

Before real users:

- Schedule off-volume backups with retention.
- Test a restore.
- Test application rollback.
- Add monitoring and actionable alerts.
- Document stale/interrupted-work reconciliation.
- Review resource limits, log rotation, secret rotation, and access control.

## 14. Recommended milestone order

| Milestone | Outcome | Required proof | Status |
| --- | --- | --- | --- |
| 1 | Foundation, configuration, local runtime | Build/health smoke test | Not started |
| 2 | Schema and persistence | Migration, constraint, rollback tests | Not started |
| 3 | Identity and authorization | Auth/authz tests | Not started |
| 4 | Administration | Service and transaction tests | Not started |
| 5 | Core lifecycle with a fake implementation | Success/failure/idempotency/concurrency tests | Not started |
| 6 | Real feature or external integration | Contract and adapter tests | Not started |
| 7 | UI/API and end-to-end flow | UI/API and database E2E tests | Not started |
| 8 | Production-shaped local rehearsal | Full release checklist | Not started |
| 9 | Isolated staging deployment | Health and safe smoke-test record | Not started |
| 10 | Backup, restore, rollback, monitoring, production release | Recovery drill and release record | Not started |

## 15. Risks, dependencies, and deferred work

| Item | Impact | Mitigation/decision | Owner | Target milestone |
| --- | --- | --- | --- | --- |
| [Risk/dependency] | [Impact] | [Action] | [Role/name] | [N] |

