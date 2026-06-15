# Runners

A **runner** is a program that walks `../fixtures/` and verifies that a host implementation produces the expected output for each fixture. Runners are language-specific; the fixture format is not.

This directory holds runner shells and pointers, not the host implementations themselves.

## Writing a runner

A minimal runner needs four pieces:

1. **YAML stream parser** — parse `profile.yaml` as a multi-document stream.
2. **JSON parser** — parse `case.json` into the structure described in [`../fixtures/README.md`](../fixtures/README.md).
3. **Host adapter** — call your host implementation with the fixture's `input` after loading the documents whose `matches` block accepts the fixture's `connection`.
4. **Deep comparator** — compare the host's actual output against `expected`. Differences MUST produce a structural diff so failures are debuggable.

### Pseudocode

```
for dir in fixtures/*:
  profile  = parseYamlStream(dir/profile.yaml)
  case     = parseJson(dir/case.json)
  bound    = [d for d in profile if matches(d.matches, case.connection)]
  actual   = host.run(stage=case.stage, overlay=bound, input=case.input)
  assertDeepEqual(actual, case.expected)
```

## Reference runner

The reference TypeScript runner lives in the [playground repo](https://github.com/civicteam/agent-profile-protocol-playground)'s `apps/app-proxy` integration tests. When the playground moves into this org, the runner will move into this directory.

## Adding a runner for your language

Open a PR adding a subdirectory:

```
runners/
  python/        # your runner
  go/
  rust/
```

Each subdirectory SHOULD include a `README.md` describing how to invoke the runner, what dependencies it has, and its current spec-version coverage.
