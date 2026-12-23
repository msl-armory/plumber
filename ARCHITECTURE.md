# Architecture

Plumber is a middleware pipeline for .NET projects that run without a host. A builder makes a handler, the handler holds the middleware, and each `InvokeAsync` call sends one request through it. The [README](README.md) introduces it, and the [wiki](https://github.com/msl-armory/plumber/wiki) is the full documentation.

## Packages

- **`MSL.Plumber.Pipeline`** (`src/Plumber`): the builder, handler, middleware and request context. The other three depend on it, and not on each other.
- **`MSL.Plumber.Pipeline.Testing`** (`src/Plumber.Testing`): `PlumberApplicationFactory`, for running a real pipeline in tests.
- **`MSL.Plumber.Diagnostics`** (`src/Plumber.Diagnostics`): tracing and metrics middleware.
- **`MSL.Plumber.Serilog.Extensions`** (`src/Plumber.Serilog.Extensions`): request logging middleware for Serilog.

## A request's path

1. `RequestHandlerBuilder` queues configuration, logging and service callbacks. `Build` runs them and returns a `RequestHandler`.
2. `Use` adds middleware to the handler, in the order it will run.
3. The first `InvokeAsync` composes the middleware into one delegate. After that, `Use` throws `InvalidOperationException`.
4. Each `InvokeAsync` creates a service scope and a `RequestContext`, runs the pipeline, and returns `context.Response`.

If the handler has a timeout and the pipeline exceeds it, `InvokeAsync` throws `TimeoutException`.

## Tests

Each package has a test project under `tests/`. The package test projects share the rules in `tests/Architecture.Testing`. `samples/Sample.Cli` is a complete console app with its own tests.

## Design decisions

- **The handler disposes only what it owns.** It disposes a service provider it built, and never one you passed in.
- **The request context isn't synchronized.** Middleware runs in sequence, as in ASP.NET Core, so middleware that starts parallel work must not share the context with it.
- **The root service provider is internal.** Middleware uses the scoped `RequestContext.Services`. Only the testing package exposes the root.
- **Middleware is checked when it's added.** `Use<T>` validates the shape of the class, so a mistake fails at startup and not on the first request.

[docs/agents/architecture.md](docs/agents/architecture.md) lists the finer invariants to know before you change the code.
