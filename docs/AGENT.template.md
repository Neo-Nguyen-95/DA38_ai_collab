# [Project name] — agent handoff

Last updated: [YYYY-MM-DD HH:MM timezone]

This is a living operational handoff. Record only verified facts. Never include
passwords, API keys, private tokens, personal data, or production data.

## Current state

[Two or three sentences stating which milestone is complete, what environment
is working, and the most important limitation.]

### Local development

- Repository: `[absolute path or clone instruction]`
- Application endpoint: `[URL]`
- Database/service endpoint: `[safe local endpoint]`
- Runtime/project name: `[container or process identifier]`
- Local secret/config note: [Where it lives and why it must not be committed.]

### Staging/production

- Host/target: `[non-secret identifier]`
- Application directory: `[path]`
- Runtime/project name: `[identifier]`
- Environment file or secret source: `[location, not contents]`
- Application origin/public endpoint: `[URL or intentionally omitted reason]`
- Database exposure: `[private/public boundary]`
- Deployed release: `[tag and commit SHA]`
- Deployment timestamp: `[timestamp and timezone]`
- Health/smoke-test result: `[verified result and date]`
- Backup/restore status: `[verified result and date]`

State how source code is synchronized and identify the source of truth.

## Implemented milestones

### Milestone [N] — [name]

- [Implemented behavior.]
- [Important constraint or architecture choice.]
- [Migration, endpoint, command, or artifact added.]
- [Tests or operational evidence that passed.]
- [Known limitation that belongs to this milestone.]

Repeat for each completed or partially completed milestone. Distinguish
“implemented” from “deployed” and “verified.”

## Important architecture conventions

- [Layering/dependency rule.]
- [Transaction ownership rule.]
- [Authorization enforcement rule.]
- [External-call and lock/transaction rule.]
- [Migration/deployment rule.]
- [Test safety guard.]
- [Secret and sensitive-data rule.]

These are constraints for future work, not a summary of every design detail.
Link to `ARCHITECTURE.md` and `DATA_MODEL.md` for authoritative definitions.

## Common commands

Run commands from `[repository root]` using `[shell]`.

Start development:

```text
[exact command]
```

Check health/status:

```text
[exact command]
```

Apply and inspect migrations:

```text
[exact commands]
```

Run formatting, linting, and tests:

```text
[exact commands]
```

Create/bootstrap required operator access:

```text
[interactive command; no credentials]
```

Deploy the exact release:

```text
[exact guarded deployment command]
```

Inspect production safely:

```text
[read-only health/log/status commands that do not print secrets]
```

Destructive-operation warnings:

- Never [project-specific destructive command or action].
- Never print or copy [secret/production-data locations].
- [Required backup or target verification before a risky operation.]

## Test coverage currently present

- [Behavior and boundary covered.]
- [Database/transaction behavior covered.]
- [Integration/provider behavior covered.]
- [UI/API behavior covered.]
- [Deployment/release checks covered.]

List behavior, not only test filenames. Mention important gaps below instead of
implying complete coverage.

## Current task

**Objective:** [One concrete current outcome.]

Current evidence:

- [What is already complete.]
- [What was last verified.]

Next actions:

1. [Next safe, concrete action.]
2. [Following action.]
3. [Verification and documentation update.]

Completion criteria:

- [Observable criterion.]
- [Required automated test or operational evidence.]
- [Required documentation or release record.]

## Not implemented yet

- [Specific missing behavior or operational control.]
- [Known limitation or production blocker.]
- [Deferred retry/recovery path.]
- [Missing test or verification.]

## Known risks and blockers

| Risk/blocker | Impact | Current mitigation | Next decision/action |
| --- | --- | --- | --- |
| [Item] | [Impact] | [What currently reduces risk] | [Required follow-up] |

## Handoff update checklist

Before ending a meaningful work session:

- Update the timestamp and current state.
- Move only verified work into implemented milestones.
- Record exact commands and results needed to resume.
- Update the current task and ordered next actions.
- Add newly discovered limitations, risks, and test gaps.
- Remove stale statements and commands.
- Confirm no secrets or sensitive production data were added.
