---
name: gofiber-v2
description: Implement, review, or debug Go Fiber v2 routes, handlers, middleware, request contexts, and error handling. Use when a Go project imports github.com/gofiber/fiber/v2; do not apply v3 APIs without a migration request.
---

# GoFiber v2

## Check the version first

Read `go.mod` and use documentation for the installed major version. This repository currently uses Fiber v2; current Fiber v3 examples are not interchangeable by assumption.

## Request handling

1. Keep `*fiber.Ctx` inside the handler lifecycle. Fiber v2 optimizes by reusing request data: copy strings, byte slices, or other request-derived references before retaining them or passing them to asynchronous work. `fiber.Config.Immutable` is an alternative only when its documented tradeoffs fit the app.
2. When downstream code needs a standard context, use `c.UserContext()` and pass it through service, database, and RPC calls. Use `c.SetUserContext(ctx)` to attach an application context; do not assume Fiber's request context is `net/http.Request.Context()`.
3. Validate and normalize untrusted path, query, header, and body input at the HTTP boundary. Keep business rules in the existing service/domain layer.
4. Return handler errors to Fiber. Map known domain errors to stable HTTP statuses in the existing error handler; use `errors.As` for `*fiber.Error`. Keep internal diagnostics out of client responses.
5. Add recovery middleware only when the app's policy requires panic recovery; Fiber v2 does not recover handler panics by default.

## Verify

Follow this repo's route and middleware patterns. Exercise the changed behavior through Fiber's test API or the project's existing HTTP tests, including the expected status and response body. Do not migrate Fiber or add middleware solely because an example recommends it.

## Primary references

- [Fiber v2 Ctx API](https://docs.gofiber.io/v2.x/api/ctx)
- [Fiber v2 error handling](https://docs.gofiber.io/v2.x/guide/error-handling)
- [Fiber v2 `App.Test` API](https://docs.gofiber.io/v2.x/api/app#test)
- [Fiber v2 zero-allocation notes](https://docs.gofiber.io/v2.x/#zero-allocation)
