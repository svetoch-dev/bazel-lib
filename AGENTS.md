# bazel-lib

## Shared Rod context

Before work, read the [shared rules](https://github.com/svetoch-dev/rod-docs/blob/docs/rep-7-context-map/docs/ai/shared-rules.md), [map.md](https://github.com/svetoch-dev/rod-docs/blob/docs/rep-7-context-map/docs/ai/map.md), and [repositories.md](https://github.com/svetoch-dev/rod-docs/blob/docs/rep-7-context-map/docs/ai/repositories.md) on the temporary `rod-docs` branch `docs/rep-7-context-map`. Verify that ref before using a local copy. Pause dependent work if required instructions are unavailable.

## Purpose

This repository is the `svetoch_bazel_lib` Bazel module. It provides reusable build macros, repository rules, Python infrastructure libraries, operational scripts, and images for Rod and consuming repositories. Consumers own their environment configuration and deployment targets. The external `bazel_lib` dependency is a separate upstream library.

## Repository map

Start here, then open the affected block and its callers. Resolve the Bazel library ref and wiring from the consumer's `MODULE.bazel` and `BUILD.bazel`.

| Path | Inputs | Outputs and consumers | Where to read next |
|---|---|---|---|
| `tools/` | Bazel declarations, source files, and product configuration | Macros, generated files, build targets, and lint rules for Bazel packages | [Starlark context](tools/AGENTS.md) |
| `terraform/` | Terraform input schema and environment substitution from `tf()` | HCL variable template for `tools/macros/tf.bzl`. Schema changes also affect the Python runtime model. | [Schema template](terraform/tf_variables.tf.tpl), [Starlark context](tools/AGENTS.md), [Python context](rod/libs/py/AGENTS.md) |
| `rod/libs/py/` | Workspace settings, runtime tfvars, and caller arguments | Python libraries for operational scripts and other Bazel packages | [Python context](rod/libs/py/AGENTS.md) |
| `rod/scripts/` | Caller targets, workspace settings, and Python libraries | Bootstrap, deployment, Helm app setup, and backup restore entry points for consuming workspaces | [Script context and effects](rod/scripts/AGENTS.md) |
| `deps/` | Python requirements, Debian inputs, and image BUILD declarations | Dependency locks, keyrings, and image layers for Bazel packages and CI | [Dependencies and images](deps/AGENTS.md) |
| `upgrade/` | Changes to released interfaces and dependencies | Migration steps for consumers updating the library | [Upgrade guides](upgrade/) |

## Local rules

- Treat public labels, Starlark load paths/symbols, generated target and artifact names, Python imports, and consumer configuration fields as interfaces. Check affected callers and existing migration guidance before changing them; agree intentional compatibility breaks.
- Trace two independent paths from consumer `terraform.tfvars.json`: `load_file.json`/`override_repo` to Starlark `tfvars` and generated Terraform inputs; and `CommonPaths.tfvars_file` to the Python `TfVars` model. Check both when changing the contract. Keep product configuration in the consumer; use declarations and neutral fixtures for analysis.
- Runtime paths come from the consuming workspace through [CommonPaths](rod/libs/py/settings/__init__.py). Inspect the resolved caller scope and the affected operational context before executing helpers or generated targets.

## Checks

- For guide-only edits, check Markdown links and `git diff --check`.
- For Starlark changes, use `bazel test //:lint`. For Python changes, inspect the affected package's `BUILD.bazel` and use its declared `:tests` and `:lint` targets.
- [PR CI](.github/workflows/pr.yaml) runs `bazel test //...` in its configured Bazelisk image. Build affected artifact targets when a change needs output verification; broad `bazel build //...` is a separate check.
- `bazel run //:lint_fix_all` writes source changes. Dependency updaters and operational runners have their own effects in the scoped guides. Bazel can resolve/download dependencies and write local outputs; inspect [.bazelrc](.bazelrc), its optional local import, and [MODULE.bazel](MODULE.bazel) for the execution context.
