Release type: minor

Schema extensions can now be passed as a factory:

```python
schema = strawberry.Schema(
    Query,
    extensions=[
        lambda: MaxTokensLimiter(max_token_count=100),
    ],
)
```

Strawberry constructs a fresh extension for every request, fixing a
race condition where extension instances shared across concurrent
requests (asyncio.gather, threaded execute_sync) could observe each
other's `ExecutionContext` or, for built-in tracing extensions
(`ApolloTracingExtension`, `ApolloFederationTracingExtension`,
`DatadogTracingExtension`, `OpenTelemetryExtension`), produce mixed
tracing data.

Passing an extension instance directly is now deprecated. The schema's
`extensions` parameter no longer accepts `SchemaExtension` instances at
the type level, so type checkers (mypy, pyright) will flag existing
call sites. At runtime, instances are still tolerated for backward
compatibility — the instance is shallow-copied per request and a
`DeprecationWarning` is emitted. Switch to the factory form (or pass
the class) to silence both.
