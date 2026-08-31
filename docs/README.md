# Project documentation templates

These templates preserve the documentation flow used by this project while
remaining reusable for other applications.

## Recommended order

1. Copy `PRD.template.md` to `docs/PRD.md` and define the product boundary and
   traceable requirements.
2. Copy `ARCHITECTURE.template.md` to `docs/ARCHITECTURE.md` and map those
   requirements to system boundaries, runtime flows, and technology choices.
3. Copy `DATA_MODEL.template.md` to `docs/DATA_MODEL.md` and express persistent
   entities, relationships, controlled values, and integrity rules.
4. Copy `MVP_plan.template.md` to `docs/MVP_plan.md` and turn the design into an
   ordered, verifiable implementation path.
5. Copy `AGENT.template.md` to `docs/AGENT.md` once implementation starts. Keep
   it current as the operational handoff for the next developer or coding agent.

Replace every square-bracket placeholder. Delete examples and optional sections
that do not apply. Keep decisions in one authoritative document and link to it
from the others instead of duplicating details.

## Document responsibilities

| Document | Answers | Update when |
| --- | --- | --- |
| PRD | What must the product do, for whom, and what is excluded? | Scope or behavior changes |
| Architecture | How is the system divided and how does it behave at runtime? | Boundaries, flows, integrations, or deployment change |
| Data model | What is persisted and which invariants must always hold? | Schema or integrity rules change |
| MVP plan | In what order will the product be built and how is each step proven? | Sequence, acceptance criteria, or release plan changes |
| Agent handoff | What is true now, what is next, and how can work continue safely? | After every meaningful implementation or operations change |

## Consistency checklist

- Every MVP feature has a stable requirement ID in the PRD.
- Architecture components and flows can be traced to those requirements.
- Data integrity rules support the business rules in the PRD.
- MVP milestones have observable completion criteria and required tests.
- The agent handoff describes verified current state, not intended future state.
- Commands are runnable from the stated directory and contain no secrets.
- Unresolved risks and deferred work appear explicitly in the plan and handoff.

