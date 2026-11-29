# factory-demo-service — agent instructions

A tiny, dependency-free HTTP service (Node's standard library only).

## Commands

- Test: `node --test`
- Run: `node src/server.mjs`

## Conventions

- Keep the service **dependency-free** — Node's standard library only.
- Every route has a test in `test/`.
- Run `node --test` before you consider a change done.
