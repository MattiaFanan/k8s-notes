# Using `--skip-tests` with `helm template`

The `--skip-tests` flag on `helm template` excludes manifests located under `templates/tests/` from the rendered Kubernetes YAML output.

## Why Use `--skip-tests`
- **Clean GitOps or `kubectl apply` manifests:** When rendering a chart into static YAML for GitOps pipelines or manual `kubectl apply`, you usually only want application and infrastructure resources—not test Pods, Jobs, or helper objects meant for `helm test`.
- **Skips the entire `templates/tests/` folder:** Any template inside `templates/tests/` is omitted during rendering, including supporting objects (such as test `ServiceAccount`, `Role`, or `RoleBinding` manifests) even if they do not have a `helm.sh/hook` annotation.
- **Does not remove tests from the chart or `.tgz`:** Passing `--skip-tests` only affects `helm template` output; your test files stay in `templates/tests/` and remain part of `helm package` archives unless excluded in `.helmignore`.

## `--skip-tests` vs. `--no-hooks`
- **`--skip-tests` (`helm template`):** Skips rendering files inside `templates/tests/`.
- **`--no-hooks` (`helm install`, `helm upgrade`, `helm rollback`, `helm uninstall`, and `helm template`):** Targets lifecycle hooks (`helm.sh/hook` such as `pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`) rather than `templates/tests/` as a directory.

## Commands and Verification

```bash
# Render all manifests including templates/tests/
helm template my-release ./my-app

# Render manifests while skipping templates/tests/
helm template my-release ./my-app --skip-tests > rendered-manifests.yaml
```

### How to Verify
Search the rendered output for a resource defined in `templates/tests/` (such as `test-connection`):

```bash
grep -n "test-connection" rendered-manifests.yaml
```

If `--skip-tests` excluded the test file, `grep` returns no matches (exit code `1`).