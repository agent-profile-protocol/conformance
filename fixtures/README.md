# Fixture format

Each fixture is a directory containing exactly two files:

```
<NN>-<name>/
  profile.yaml    # the profile under test (multi-document YAML, per the spec)
  case.json       # connection metadata, inputs, expected outputs
```

## `case.json` schema

```jsonc
{
  "name": "Human description of what this fixture exercises",
  "spec": "02-tool-transforms.md#filter",   // anchor in the spec
  "stage": "list" | "request" | "response",

  "connection": {
    "name": "github",         // matched against profile's `matches.name`
    "type": "mcp",            // optional; defaults to "mcp" if omitted
    "version": "0.1.0"        // optional; the UPSTREAM connection version, matched against `matches.version`
  },

  // ─── Stage-specific input ──────────────────────────────────────────────
  // For `stage: list`:
  "input": {
    "tools": [ /* upstream MCP `tools/list` response */ ]
  },
  // For `stage: request`:
  "input": {
    "call": { "name": "...", "arguments": { /* ... */ } }
  },
  // For `stage: response`:
  "input": {
    "call": { "name": "...", "arguments": { /* ... */ } },
    "response": { /* upstream response body */ }
  },

  // ─── Stage-specific expected output ────────────────────────────────────
  // For `stage: list`:
  "expected": {
    "tools": [ /* agent-facing list after transforms + list guardrails */ ]
  },
  // For `stage: request`:
  "expected": {
    "outcome": "dispatch" | "block" | "require-approval",
    "dispatchedTo": { "name": "...", "arguments": { /* ... */ } },  // when "dispatch"
    "reason": "..."                                                  // when "block"
  },
  // For `stage: response`:
  "expected": {
    "outcome": "deliver" | "block" | "redact",
    "delivered": { /* body the agent receives */ }
  }
}
```

`notes` (optional) — free-form description, useful for cross-references.

Note: the profile document's top-level `version` field (e.g. `version: 0.1.0`) is the *protocol* version. The `connection.version` above is the *upstream connection's* version, which `matches.version` ranges are tested against.

## What a runner does

A runner walks `fixtures/`, and for each directory:

1. Parses `profile.yaml` as a multi-document YAML stream.
2. Parses `case.json`.
3. Loads the documents whose `matches` block accepts the fixture's `connection`.
4. Materialises the host's behaviour against the fixture's `input` (per `stage`).
5. Deep-compares the result to `expected`.

Mismatches MUST fail the fixture loudly with a structural diff. See [`../runners/README.md`](../runners/README.md).
