# Troubleshooting Guide

This guide covers every real issue encountered during setup and live execution on GitHub Actions, along with exact fixes.

## 1. Dependabot Fails on Missing Ecosystems (`npm`, `pip`, `docker`, `maven`, etc.)

**Symptom:** Multiple red Dependabot workflow runs in the Actions tab with `Dependabot encountered an error performing the update`.

**Why:** `.github/dependabot.yml` lists package ecosystems whose manifest files (`package.json`, `requirements.txt`, `pom.xml`, `go.mod`, `Cargo.toml`, `composer.json`, `Dockerfile`, etc.) do not exist in that repository.

**Fix:**
- Keep only the ecosystems that actually exist in that repository (for example, this central pipeline repo only keeps `github-actions`).
- Use [`examples/dependabot.yml`](../examples/dependabot.yml) as your starting template when onboarding a new repo, and remove unused entries before committing.

## 2. Trivy Fails With Exit Code 1 Even With `exit-code: "0"`

**Symptom:** `Run Trivy filesystem scan (JSON)` fails with `Process completed with exit code 1.`

**Why:** `aquasecurity/trivy-action` writes to `output: "reports/trivy.json"`. If the `reports/` directory has not been created yet, Trivy exits with code 1.

**Fix:** Add a step right before `aquasecurity/trivy-action`:
```yaml
- name: Prepare reports directory
  shell: bash
  run: mkdir -p reports
```

## 3. Semgrep Fails With `ERROR` on Workflow YAML Files

**Symptom:** `Semgrep found N ERROR-severity security issue(s).`

**Why:** Interpolating `${{ ... }}` directly inside `run:` shell commands triggers Semgrep's `run-shell-injection` ERROR rule (especially with PR-controlled contexts like `github.event.pull_request.head.repo.full_name`).

**Fix:** Pass every GitHub Actions expression through `env:` and reference the environment variable in Bash:
```yaml
- name: Example safe step
  shell: bash
  env:
    EVENT_NAME: ${{ github.event_name }}
  run: |
    if [ "$EVENT_NAME" = "pull_request" ]; then
      echo "Pull request detected"
    fi
```

## 4. `actionlint` Fails on `ubuntu-latest` (Passes Locally)

**Symptom:** `actionlint` exits with code 1 in GitHub Actions, even when `actionlint` passes locally on Windows or without ShellCheck installed.

**Why:** On `ubuntu-latest`, `shellcheck` is pre-installed, so `actionlint` automatically invokes `shellcheck` on every `run:` block. Style warnings such as **`SC2129`** (multiple individual `echo ... >> "$GITHUB_OUTPUT"` redirects) cause exit code 1.

**Fix:**
- Group consecutive redirects into one block:
  ```bash
  {
    echo "has_npm=${HAS_NPM}"
    echo "has_python=${HAS_PY}"
  } >> "$GITHUB_OUTPUT"
  ```
- Test locally with ShellCheck enabled:
  ```bash
  actionlint -shellcheck /path/to/shellcheck
  ```

## 5. Caller Workflow Ignores `false` on Manual `workflow_dispatch`

**Symptom:** Setting a boolean input (like `upload_sarif: false` or `run_tests: false`) during a manual run still executes as `true`.

**Why:** The pattern `${{ github.event_name == 'workflow_dispatch' && inputs.flag || true }}` evaluates `true && false || true` → **`true`**.

**Fix:** Use:
```yaml
upload_sarif: ${{ github.event_name != 'workflow_dispatch' || inputs.upload_sarif }}
```

## 6. Branch Protection Checks Don't Appear in Search

**Symptom:** Searching for `Security Review / Security Summary` in **Settings → Branches → Branch protection rules** returns no results.

**Why:** GitHub only populates status checks after the workflow has actually run at least once on the repository.

**Fix:** Commit `.github/workflows/devsecops.yml` to `main`, wait for the first Actions run to complete, then refresh the Branch Protection page and select:
- `Security Review / Security Summary`
- `Dependency Audit / Dependency Audit Summary`
- `Code Quality / Code Quality Summary`

## 7. SARIF Upload Fails on Fork Pull Requests

**Symptom:** `Resource not accessible by integration` when calling `upload-sarif`.

**Why:** GitHub automatically restricts `GITHUB_TOKEN` to read-only for pull requests originating from forks.

**Behavior:** Our workflows automatically detect fork PRs and skip SARIF upload. Downloadable SARIF/JSON artifacts are still attached to the workflow run, and status checks still block merging if policy thresholds are violated.

## 8. Gitleaks Reports a False Positive or Real Secret

1. **If the secret is real:** Revoke and rotate it immediately. Removing it in a new commit does **not** erase it from Git history.
2. **If it is a verified false positive:** Add a narrow, documented `.gitleaks.toml` allowlist rule in your repository rather than disabling `fail_on_secrets`.

## 9. Trivy Fails on Unfixed or Accepted CVEs

1. Check the `trivy-security-report` or `trivy-dependency-report` artifact for the CVE ID, package, and fixed version.
2. Upgrade the affected dependency whenever a fix exists.
3. For temporary exceptions, add the CVE ID with a reason, owner, and expiration date to `.trivyignore`.
4. For gradual onboarding of legacy repositories, temporarily raise `max_high_vulnerabilities` in your caller workflow `with:` block.

## 10. Semgrep Cannot Download Rulesets

Ensure the runner has outbound HTTPS access to `semgrep.dev` and that ruleset names in `semgrep_configs` are valid open-source registry entries (e.g. `p/security-audit`, `p/owasp-top-ten`, `p/secrets`). No Semgrep Cloud token is required.

## 11. Code Quality Job Fails Because `npm run lint` or `pytest` Fails

The pipeline only executes linters/tests that are already configured in the repository. Run the same command locally to reproduce and fix the failure.
