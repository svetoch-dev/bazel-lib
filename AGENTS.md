# bazel-lib

## Shared Rod context

Before work, read the shared [AGENTS.md](https://github.com/svetoch-dev/rod-docs/blob/docs/rep-7-context-map/docs/ai/AGENTS.md), [map.md](https://github.com/svetoch-dev/rod-docs/blob/docs/rep-7-context-map/docs/ai/map.md), and [repositories.md](https://github.com/svetoch-dev/rod-docs/blob/docs/rep-7-context-map/docs/ai/repositories.md) on the temporary `rod-docs` branch `docs/rep-7-context-map`. Verify that ref before using a local copy. Pause dependent work if required instructions are unavailable.

## Purpose

This repository is the `svetoch_bazel_lib` Bazel module. It provides reusable build macros, repository rules, Python infrastructure libraries, operational scripts, and images for Rod and consuming repositories. Consumers own their environment configuration and deployment targets. The external `bazel_lib` dependency is a separate upstream library.

## Repository map

```text
rod / consuming repository
└─ bazel-lib [you are here]
   ├─ tools/          Starlark macros, rules, repository extensions, lint
   ├─ rod/libs/py/    reusable Python libraries and package tests
   ├─ rod/scripts/    bootstrap, deployment, Helm, and restore entrypoints
   ├─ deps/           Python dependencies, Debian keys, and image definitions
   ├─ terraform/     Terraform input schema template
   └─ upgrade/       consumer migration guides
```

Start here even from a nested directory. Resolve the consumer's selected library source and its `MODULE.bazel`/`BUILD.bazel` wiring, then load only the affected context below and its relevant files. Include callers when changing an interface.

| Task | Context to load |
|---|---|
| Macros, custom rules, repository extension, or lint | [Tools](tools/AGENTS.md) |
| Terraform input schema, rendering, or generated targets | [Tools](tools/AGENTS.md), [Python](rod/libs/py/AGENTS.md), and [schema template](terraform/tf_variables.tf.tpl) |
| Python helpers, provider clients, or package tests | [Python](rod/libs/py/AGENTS.md) |
| Bootstrap, deploy, Helm application setup, or restore | [Operational scripts](rod/scripts/AGENTS.md); include the affected library or macro |
| Dependencies, image layers, or bundled runtime scripts | [Dependencies and images](deps/AGENTS.md) |
| Consumer migration | Relevant context above and [upgrade guides](upgrade/) |

## Local rules

- Treat public labels, Starlark load paths/symbols, generated target and artifact names, Python imports, and consumer configuration fields as interfaces. Check affected callers and existing migration guidance before changing them; agree intentional compatibility breaks.
- Trace two independent paths from consumer `terraform.tfvars.json`: `load_file.json`/`override_repo` to Starlark `tfvars` and generated Terraform inputs; and `CommonPaths.tfvars_file` to the Python `TfVars` model. Check both when changing the contract. Keep product configuration in the consumer; use declarations and neutral fixtures for analysis.
- Runtime paths come from the consuming workspace through [CommonPaths](rod/libs/py/settings/__init__.py). Inspect the resolved caller scope and the affected operational context before executing helpers or generated targets.

## Checks

- For guide-only edits, check Markdown links and `git diff --check`.
- For Starlark changes, use `bazel test //:lint`. For Python changes, inspect the affected package's `BUILD.bazel` and use its declared `:tests` and `:lint` targets.
- [PR CI](.github/workflows/pr.yaml) runs `bazel test //...` in its configured Bazelisk image. Build affected artifact targets when a change needs output verification; broad `bazel build //...` is a separate check.
- `bazel run //:lint_fix_all` writes source changes. Dependency updaters and operational runners have their own effects in the scoped guides. Bazel can resolve/download dependencies and write local outputs; inspect [.bazelrc](.bazelrc), its optional local import, and [MODULE.bazel](MODULE.bazel) for the execution context.
