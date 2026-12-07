# Helm Chart & Subchart Tutorial

## 1. Create the Chart Structure
Scaffold a new chart directory, then replace `Chart.yaml`, `values.yaml`, and `templates/deployment.yaml` with the files below:

```bash
helm create my-app
```

Directory layout:
- `Chart.yaml`: Chart metadata (`version`, `appVersion`) and subchart `dependencies`.
- `values.yaml`: Default values, subchart overrides, and `global` variables shared across all charts.
- `templates/deployment.yaml`: Kubernetes Deployment rendered with Go/Sprig template actions.

## 2. Template Logic (`if`, `with`, `global`, `range`)
- `{{- if ... }}` ... `{{- else }}` ... `{{- end }}`: Conditional blocks using operators like `eq`, `ne`, `and`, `or`, `not`.
- `{{- with .Values.image }}` ... `{{- end }}`: Rescopes `.` to `.Values.image`. Inside `with`, use `$` (`$.Values`, `$.Release`) to access top-level objects.
- `{{- range ... }}` ... `{{- end }}`: Iterates over lists or maps.
- `.Values.global.<key>`: Accessible in both the parent chart and every subchart.
- `{{-` and `-}}`: Trims leading/trailing whitespace and newlines so YAML indentation stays valid.

## 3. Subcharts
Declare subcharts in `Chart.yaml` under `dependencies`, then pull them into `charts/`:

```bash
helm dependency update ./my-app
```

Override subchart values in `values.yaml` under a key matching the subchart's `name` (or `alias`).

## 4. Validate, Package, and Deploy
Lint the chart, render locally to verify, package into a `.tgz` archive, and install:

```bash
# Validate syntax and values
helm lint ./my-app

# Preview rendered YAML locally
helm template my-release ./my-app --set global.environment=production

# Export to a versioned .tgz archive (creates my-app-0.1.0.tgz)
helm package ./my-app

# Install from the packaged .tgz archive
helm install my-release ./my-app-0.1.0.tgz --set global.environment=production

# Optional: Push to an OCI registry
helm push ./my-app-0.1.0.tgz oci://[registry.example.com/charts](https://registry.example.com/charts)
```