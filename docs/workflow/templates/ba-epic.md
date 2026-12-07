# Epic: <outcome-oriented title>

> Tracker: <issue/work-item link> · Spec: <link> · MR: <link>
> Status: draft | ready | in progress | done

## Problem

<What hurts today, for whom, and what happens if nothing changes. No solution yet.>

## Outcome

<One paragraph: the world after this epic. Measurable if possible.>

## Actors

| Actor | Needs |
| --- | --- |
| <user/role> | <what they need to do> |
| <system/service> | <what it needs to exchange> |

## Scope

- In: <capabilities included>
- Out (non-goals): <explicitly excluded, with the reason>

## Acceptance criteria

Every criterion must be observable by a test or a manual check.

1. Given <state>, when <action>, then <observable result>.
2. Given <state>, when <action>, then <observable result>.

## Non-functional requirements

| Concern | Requirement |
| --- | --- |
| Latency | <p95/p99 for which endpoint> |
| Availability | <what may fail and for how long> |
| Security / PII | <authz rule, data classification, masking> |
| Audit | <what must be recorded, for how long> |
| Compatibility | <API/proto/db clients that must keep working> |
| Volume | <expected rows/rps/growth> |

## Affected surfaces

- HTTP (Fiber): <routes>
- gRPC: <services/methods>
- Persistence (GORM/Postgres): <tables>
- External systems: <integrations>

## Dependencies and risks

| Item | Owner | Status |
| --- | --- | --- |
| <dependency> | | |
| <risk + mitigation> | | |

## Rollout

<Feature flag? Canary? Migration order? Who is on call?>

## Open questions

- [ ] <question> → <owner> (blocks spec? yes/no)

## Definition of Ready

- [ ] Problem is solution-free and testable criteria exist
- [ ] Actors and affected surfaces named
- [ ] Non-goals explicit
- [ ] NFRs stated
- [ ] Data migration and rollout known
- [ ] Open questions resolved or listed as blockers
