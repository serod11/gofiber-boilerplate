# GoFiber boilerplate

- For Go work, use `.agents/skills/go-skills-router` to select only the relevant expert guidance. Check version-sensitive recommendations against `go.mod` (Go 1.21) and existing repository patterns; do not upgrade the toolchain or add dependencies incidentally.
- `gofiber-v2` is the project-specific HTTP guidance. Adapt generic `go-api-design` examples to Fiber v2 rather than copying `net/http` APIs.
- `postgresql-go` captures this repository's GORM context; pair it with `go-database` or `postgres-best-practices` for broader SQL/PostgreSQL guidance. Do not treat `AutoMigrate` as a reviewed production migration process or apply remote changes without explicit authorization.
- This repository has no gRPC dependency. Use `go-grpc` only for work that actually requires gRPC; do not add it incidentally.
