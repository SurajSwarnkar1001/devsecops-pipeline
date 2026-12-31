# Configuration Reference

Policy defaults are documented in [`config/security-config.yml`](../config/security-config.yml) and exposed as typed `workflow_call` inputs on every reusable workflow so calling repositories can override settings without duplicating scanner logic.

## Reusable Security Pipeline (`reusable-security.yml`)

| Input | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `fail_on_secrets` | boolean | `true` | Fail when Gitleaks or Trivy detects hardcoded secrets or tracked `.env` files. |
| `fail_on_critical` | boolean | `true` | Fail when Trivy reports any `CRITICAL` vulnerability. |
| `max_high_vulnerabilities` | number | `0` | Maximum `HIGH` severity findings allowed before failing. |
| `fail_on_semgrep_error` | boolean | `true` | Fail when Semgrep reports `ERROR` severity findings. |
| `semgrep_configs` | string | `"p/security-audit p/owasp-top-ten p/secrets"` | Space-separated open-source Semgrep rulesets (no paid token needed). |
| `trivy_severity` | string | `"CRITICAL,HIGH"` | Comma-separated severities evaluated by Trivy. |
| `fail_on_shellcheck` | boolean | `true` | Fail when ShellCheck reports warnings or errors. |
| `fail_on_hadolint` | boolean | `true` | Fail when Hadolint reports warnings or errors in Dockerfiles. |
| `fail_on_actionlint` | boolean | `true` | Fail when actionlint reports issues in workflow files. |
| `upload_sarif` | boolean | `true` | Upload SARIF reports to Code Scanning when permissions allow. |
| `artifact_retention_days` | number | `14` | Number of days workflow report artifacts are retained. |

## Reusable Dependency Audit Pipeline (`reusable-dependency-audit.yml`)

| Input | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `fail_on_critical` | boolean | `true` | Fail on any `CRITICAL` dependency vulnerability. |
| `max_high_vulnerabilities` | number | `0` | Maximum allowed `HIGH` dependency vulnerabilities. |
| `trivy_severity` | string | `"CRITICAL,HIGH"` | Severities evaluated by Trivy. |
| `upload_sarif` | boolean | `true` | Upload SARIF when permitted. |
| `artifact_retention_days` | number | `14` | Artifact retention period in days. |

## Reusable Code Quality Pipeline (`reusable-quality.yml`)

| Input | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `run_tests` | boolean | `true` | Execute project test suites when explicitly configured. |
| `run_build` | boolean | `true` | Execute project build steps when explicitly configured. |
| `fail_on_quality_error` | boolean | `true` | Fail workflow when linters, builds, or tests fail. |
| `node_version` | string | `"22"` | Node.js version when `package.json` is detected. |
| `python_version` | string | `"3.12"` | Python version when Python files/manifests are detected. |
| `go_version` | string | `"stable"` | Go version when `go.mod` is detected. |
| `java_version` | string | `"21"` | Temurin JDK version when Maven/Gradle manifests are detected. |
| `dotnet_version` | string | `"8.0.x"` | .NET SDK version when `.csproj`/`.sln` is detected. |
| `php_version` | string | `"8.3"` | PHP version when `composer.json` or `.php` files are detected. |

## Ignore Files

- **`.semgrepignore`**: Excludes dependency folders, build artifacts, lockfiles, and binary assets from SAST scans.
- **`.trivyignore`**: Documented template for justified, time-bounded CVE or misconfiguration exceptions. Keep empty by default.
