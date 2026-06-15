# conformance

Conformance test fixtures for the [Agent Profile Protocol](https://github.com/agent-profile-protocol/spec).

Each fixture is a language-agnostic test case: a `profile.yaml` plus a `case.json` describing the connection metadata, the inputs (upstream tool list / incoming `tools/call` / upstream response), and the outputs the host MUST produce after applying the profile. A conformant host implementation passes every fixture.

## Status

Draft (`version: 0.1.0`). Fixtures will grow as the spec stabilises and as implementer feedback (see `PROTOCOL_FEEDBACK.md` in the playground repo) lands in the spec.

## Layout

```
fixtures/
  01-filter-include/          # list-stage: whitelist filter reduces upstream tool list
  02-alias-with-preset/       # request-stage: rename + bind a parameter the agent never sees
  03-guardrail-block-request/ # request-stage: block call whose argument is out of scope
runners/
  README.md                   # how to wire up a runner in your language
```

See [`fixtures/README.md`](./fixtures/README.md) for the fixture format and [`runners/README.md`](./runners/README.md) for how to write a conformance runner.

## Goals

- **Language-agnostic.** Fixtures use YAML (for profiles, matching the spec) and JSON (for everything else). No SDK dependency.
- **One concept per fixture.** Fixtures isolate single protocol behaviours so a failure points at one thing.
- **Stage-explicit.** Every fixture declares which stage (`list` / `request` / `response`) it exercises and provides only the inputs that stage needs.

## Non-goals

- **Not a benchmark.** Fixtures test correctness, not performance.
- **Not a parser test suite.** Fixtures assume the host has already parsed and validated the profile against the spec schema.
- **Not exhaustive.** The spec is the authority; fixtures encode representative cases, not every combinatorial corner.

## Contributing

Open a PR adding a new fixture directory. Each new fixture SHOULD:

1. Reference exactly one spec section in its `case.json` `spec` field.
2. Be runnable against the reference implementation (the playground repo) before being merged.
3. Use realistic but anonymised identifiers (`foo.com`, `fooinc`, zeroed UUIDs) — see the spec's `examples/` for the convention.
