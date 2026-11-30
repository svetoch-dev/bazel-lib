# Python infrastructure libraries

| Task | Entry paths |
|---|---|
| Workspace paths, settings, Bazel rc | [settings](settings/__init__.py), [rc](bazel/rc.py) |
| Runtime Terraform inputs, output extraction, operational helpers | [tfvars](tf/tfvars.py), [output](tf/output.py), [apply](tf/apply.py), [state](tf/state.py), [secrets](tf/secrets.py) |
| Cloud/provider operations | [cloud](cloud/), [GCP](gcp/), [YC](yc/) |
| Kubernetes clients and resources | [Kubernetes guide](k8s/README.md) |
| Git, processes, filesystem, logging | [git](git/git.py), [helpers](helpers/__init__.py), [utils](utils/logger.py) |

- Preserve consumer-relative paths from `CommonPaths` and Bazel label paths from `BazelSettings`, including environment overrides. Keep public imports and each package's explicit `BUILD.bazel` dependencies aligned with changes.
- For schema or interpolation changes, check `tf/tfvars.py`, [the HCL template](../../../terraform/tf_variables.tf.tpl), [Starlark rendering](../../../tools/utils/format.bzl), and [tf() generation](../../../tools/macros/tf.bzl). Runtime and build-time renderers are separate compatibility surfaces.
- Trace effects before invoking a helper. `apply_env_targets()` discovers labels; `apply_env()` executes them. State/import/backend helpers access or change infrastructure. `update_tfvars()` and rc creation overwrite local inputs. `run_command()` can log arguments and output, including sensitive data.
- YC bucket/service-account and name-based registry constructors can create missing resources by default; lookup callers must choose their intended behavior explicitly. Authentication/lookups and bucket-object truth tests can access the network. Kubernetes helpers include apply/delete and pod execution; use mocks for these boundaries in tests.
- Use the affected package's `:tests` and `:lint` after checking their declarations. Follow `tests.py` discovery/import wiring when adding `test_*.py` and declare file fixtures in Bazel `data`; a source glob alone does not guarantee discovery.
