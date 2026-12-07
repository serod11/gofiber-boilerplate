# <type>(<scope>): <imperative summary>

> Epic: <link> · Spec: <link> · Tracker: <issue/work item>

## What and why

<What changed and which problem it solves. Two or three sentences; details live in the spec.>

## How

<Approach, notable trade-offs, and anything a reviewer would otherwise have to reverse-engineer.>

## Test evidence

Commands actually run, with their result (paste the tail of the output):

```
$ go test ./... -race
ok  	...	2.1s

$ go test ./... -tags=integration -run TestX -count=1
--- PASS: TestX (0.42s)

$ golangci-lint run ./...
0 issues
```

## Database

- [ ] Migration included and reversible
- [ ] Ran up → seed → down on a scratch database
- [ ] `EXPLAIN (ANALYZE, BUFFERS)` checked for new/changed queries
- [ ] No table rewrite on a large table (or the plan is in the spec)

## Risk and rollout

- Risk: <low/medium/high + why>
- Feature flag: <name or none>
- Rollback: <revert code; migration down / forward-fix>
- Monitoring: <metric/alert to watch>

## Checklist

- [ ] Diff matches the spec; no unrelated changes
- [ ] Proto/generated code regenerated and committed
- [ ] Errors wrapped; no internal details leaked to clients
- [ ] Context propagated; timeouts set
- [ ] Tests cover the new scenarios and a failure path
- [ ] Backward compatible for existing clients (HTTP and gRPC)
- [ ] Docs/CHANGELOG updated if user-visible
- [ ] Reviewer is not the author
