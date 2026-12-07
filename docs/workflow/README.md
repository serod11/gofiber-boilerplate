# BA epic → spec → MR workflow

One epic = one spec = one branch = one MR. The epic says **why/what**, the spec says **how**, the MR proves it **works**.

Stack: GoFiber (HTTP) · gRPC (internal/partner APIs) · GORM (persistence) · PostgreSQL.

## Roles and gates

| Stage | Produced by | Gate (who approves) |
| --- | --- | --- |
| BA epic | BA / product | Definition of Ready (tech lead) |
| Spec | Engineer or agent, from the epic | Spec review (tech lead + DBA if schema changes) |
| Implementation | Engineer or agent | Self-check: build, lint, unit tests |
| MR | Engineer or agent | Reviewer (never the author) + CI |
| Merge | Merge owner | One approval, pipeline green |

An agent may draft every artifact and implement the change. A human owns every gate.
The writer of a change never signs off its own verification.

## Stage 0 — Intake

The epic lives in the tracker (GitHub Issue for personal repos, GitLab work item for `git.ictgroup.mn`).
It links to the spec and the MR; the spec and MR link back. Never duplicate the epic text into the spec.

Use [`templates/ba-epic.md`](templates/ba-epic.md).

## Stage 1 — Definition of Ready

The epic is ready when:

- [ ] The problem is stated without naming a solution.
- [ ] Every acceptance criterion is observable and testable (Given/When/Then).
- [ ] Actors/personas and affected endpoints (HTTP or gRPC) are named.
- [ ] Non-goals are explicit.
- [ ] NFRs are stated: latency, availability, audit trail, security/PII, data retention.
- [ ] Dependencies, data migrations, and rollout expectations are known.
- [ ] Open questions are either answered or listed as blockers.

If any box is unchecked, send the epic back rather than inventing requirements in the spec.

## Stage 2 — Spec

The spec is the engineering contract. Write it as an OpenSpec change when the behavior is durable:

```
openspec/changes/<change-id>/
  proposal.md          # why, what changes, impact
  tasks.md             # implementation checklist
  specs/<capability>/spec.md
                       # ## ADDED / MODIFIED / REMOVED Requirements
                       # ### Requirement: <name>
                       # #### Scenario: <name>
```

Use [`templates/spec.md`](templates/spec.md) as the single-file form when OpenSpec is not in the repo.

The spec must pin down, for this stack:

- **Contracts** — Fiber route + method + status codes, or the gRPC service/method and error codes.
  Bump the proto only additively within a major version. Regenerate code; never hand-edit generated files.
- **Data** — GORM model changes, the SQL migration (forward-only), indexes, backfill, and how the
  migration behaves on a non-empty table.
- **Transactions** — where the transaction begins/ends, isolation level, and lock ordering.
- **Failure modes** — timeout, retry, idempotency, partial failure, what the caller sees.
- **Observability** — log fields, metrics, trace spans, and the alert that would catch a regression.
- **Rollout** — feature flag, canary, or dark launch; and the rollback (code and migration).

## Stage 3 — Spec review

The gate checks: every epic criterion maps to a requirement scenario; contracts are versioned;
migrations are safe; security and PII are addressed; tasks are small enough to review; the test plan
can actually be executed locally. Freeze shared contracts before parallel work starts.

## Stage 4 — Implementation

Branch from trunk: `<type>/<epic-id>-<slug>`, e.g. `feat/ECP-2085-hearing-publish-sort`.

- Conventional Commits, one logical change per commit.
- TDD where practical: failing test → minimal code → refactor.
- Keep the diff inside the spec. Scope creep becomes a follow-up epic, not a bigger MR.
- Regenerate proto/swagger/GORM code and commit the generated diff together with the source change.
- Never stage a whole tree in a shared checkout (`git add -A`); stage explicit paths.

## Stage 5 — Local verification (evidence for the MR)

Run from the repo root, and paste the results into the MR:

```bash
gofmt -l . && go vet ./...
golangci-lint run ./...
go test ./... -race
# integration tests against a real Postgres, not mocks:
go test ./... -tags=integration -run 'Test<Feature>' -count=1
# migrations on a scratch database (up, seed, down):
migrate -path migrations -database "$SCRATCH_DSN" up
migrate -path migrations -database "$SCRATCH_DSN" down 1
# heavy queries:
psql "$SCRATCH_DSN" -c "EXPLAIN (ANALYZE, BUFFERS) <query>"
# gRPC contract:
grpcurl -plaintext localhost:9090 list <package>.<Service>
```

Minimum for a Go backend MR: build, vet, lint, unit tests, one integration test against real Postgres
for changed persistence code, and a migration round-trip if a migration exists.

## Stage 6 — MR

Use [`templates/mr.md`](templates/mr.md). Title follows Conventional Commits.
The MR body links the epic and the spec, states the risk, and shows evidence rather than claims.

## Stage 7 — Review

The reviewer checks two axes:

1. **Spec compliance** — does the diff implement exactly what the spec's scenarios describe?
2. **Code quality** — correctness, concurrency, error handling, SQL safety, tests.

CI must be green, including migration and integration jobs. One approval from someone other than the
author. Squash-merge with the MR title as the commit message unless the repo says otherwise.

## Stage 8 — Post-merge

- Deploy, watch the metric/alert named in the spec for one release window.
- Close the epic with the MR link and the deployed version.
- Update `CHANGELOG.md` if the repo keeps one.
- If the spec changed after approval, update the OpenSpec change and archive it.

## Stack checklists

### Fiber
- [ ] Route registered in the right group; middleware order reviewed (recover → logger → auth → handler).
- [ ] Request body limits, timeouts, and `Context` cancellation respected.
- [ ] Error handler maps domain errors to status codes; no internal error text leaks.
- [ ] Handler is thin; business logic is testable without HTTP.

### gRPC
- [ ] Proto change is additive; field numbers are never reused; `reserved` added for removed fields.
- [ ] Deadlines propagated; interceptors for auth, logging, recovery.
- [ ] Status codes are correct (`InvalidArgument` vs `NotFound` vs `Internal`), no `err.Error()` to clients.
- [ ] Streaming methods handle cancellation and partial sends.

### GORM
- [ ] Every query takes `ctx`; transactions use `WithContext`.
- [ ] No N+1: preload only what the response needs; check generated SQL for hot paths.
- [ ] Soft-delete and `Unscoped` are intentional; unique indexes coexist with soft deletes.
- [ ] Prepared statements / pool settings match the deployment; no `fmt.Sprintf` into SQL.

### PostgreSQL
- [ ] Migration is forward-only and safe on a large table (no blocking rewrite without a plan).
- [ ] New indexes justified by a query; `CREATE INDEX CONCURRENTLY` outside a transaction where needed.
- [ ] Lock ordering documented if more than one table is updated in a transaction.
- [ ] The read-only MCP role cannot write; app roles are least-privilege.

## Anti-patterns

- An epic that is really an implementation instruction ("add a column to X").
- A spec that repeats the epic instead of translating it into requirements and scenarios.
- An MR that says "tested locally" without a command and its output.
- Mixing refactor + behavior change + dependency bump in one MR.
- A migration with no rollback plan, or a code change that assumes the migration already ran.

## Appendix: backend agent toolchain (verified 2026-12-07)

Skills installed under `~/.agents/skills` (from `samber/cc-skills-golang`): `golang-database`,
`golang-grpc`, `golang-gopls`, `golang-pkg-go-dev`, `golang-testing`, `golang-error-handling`,
`golang-security`, `golang-performance`, `golang-observability`, `golang-concurrency`,
`golang-context`, `golang-code-style`, `golang-lint`, `golang-modernize`, `golang-project-layout`.
GORM: `gorm-development` (official `go-gorm/gorm-skills`).
Postgres best practices: `supabase/agent-skills@supabase-postgres-best-practices`.

Precedence for this stack: `gorm-development` for GORM code, `golang-database` for raw SQL/pgx
choices (it argues against ORMs, which does not apply to an existing GORM codebase),
`supabase-postgres-best-practices` for schema, SQL and migrations.

MCP servers registered in `~/.pi/agent/mcp.json`:

| Server | Command | Verification |
| --- | --- | --- |
| gopls | `gopls mcp` | connected, 8 tools (`go_diagnostics`, `go_search`, …) |
| pkg-go-dev | `godig mcp` | connected, 19 tools; live `godig overview github.com/gofiber/fiber` |
| golangci-lint | `golangci-lint-mcp` | connected, 2 tools (`golangci_lint_guide`, `golangci_lint_parse`) |
| postgres | `pgedge-pg-mcp-svr -db-host localhost …` | connected, 7 tools; SELECT returned 3 rows through MCP, INSERT rejected read-only |
| grpc | `grpcmcp -descriptors …` | MCP tools/list exposed `smoke_v1_Greeter__SayHello` from a descriptor set |

Not globally registered on purpose: `grpcmcp` needs a per-project `-url`/`-descriptors`, and the
Postgres server currently points at the `pi_mcp_smoke` database with a read-only role.
