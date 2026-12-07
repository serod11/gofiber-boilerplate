# Spec: <capability or change title>

> Change ID: `<kebab-case-id>` · Epic: <link> · Status: draft | review | approved
> Owner: <name> · Reviewers: <tech lead, DBA, security if needed>

## Why

<One paragraph from the epic: the problem and the outcome. Link the epic; do not paste it.>

## Scope

- In: <what this change does>
- Out: <what it deliberately does not do>

## Existing behavior

<What happens today, with file/package/endpoint references.>

## Proposed behavior

### Requirement: <short, testable name> ADDED | MODIFIED | REMOVED

<The normative statement: "The system SHALL ...">

#### Scenario: <name>

- Given <state>
- When <action>
- Then <observable result>

### Requirement: <second requirement>

#### Scenario: <name>

- Given ...
- When ...
- Then ...

## Contracts

### gRPC

| Item | Value |
| --- | --- |
| Service / method | `<pkg.Service/Method>` |
| Request / response | `<Message> → <Message>` |
| Error codes | `InvalidArgument`, `NotFound`, … |
| Compatibility | additive; fields reserved, never reused |

<proto diff summary; generated code is committed>

### HTTP (Fiber)

| Method | Path | Auth | Success | Errors |
| --- | --- | --- | --- | --- |
| GET | /api/v1/... | bearer | 200 | 400, 404 |

## Data model and migrations

| Item | Value |
| --- | --- |
| GORM models | `internal/.../model.go` |
| Migration file | `migrations/000X_<name>.up.sql` |
| Backfill | yes/no, batch size, duration estimate |
| Index | `<name>` on `<table>(<cols>)` justified by `<query>` |
| Rollback | `down.sql` + code rollback order |

## Design decisions

| Decision | Alternatives | Why |
| --- | --- | --- |
| <choice> | <other option> | <reason, constraint> |

## Tasks

- [ ] Proto/OpenAPI change + regeneration
- [ ] Migration + GORM model
- [ ] Repository layer + integration test
- [ ] Service layer + unit tests
- [ ] HTTP/gRPC handler + contract test
- [ ] Observability (log fields, metrics, span)
- [ ] Docs / CHANGELOG

## Test plan

| Layer | What | Command |
| --- | --- | --- |
| Unit | | `go test ./internal/...` |
| Integration (real Postgres) | | `go test ./... -tags=integration` |
| gRPC contract | | `grpcurl ...` |
| Migration | up → seed → down | `migrate ...` |
| Manual | | |

## Rollout and rollback

- Rollout: <flag/canary/order: migration before code?>
- Rollback: <code revert, migration down or forward-fix>
- Monitoring: <metric, dashboard, alert, expected signal>

## Risks and open questions

| Risk | Impact | Mitigation |
| --- | --- | --- |
| | | |
