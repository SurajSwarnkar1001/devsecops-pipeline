# Troubleshooting Guide

## SARIF Upload Fails on Fork Pull Requests

**Symptom:** `Resource not accessible by integration` when calling `upload-sarif`.

**Why:** GitHub automatically restricts `GITHUB_TOKEN` to read-only for pull requests originating from forks.

**Behavior:** Our workflows automatically detect fork PRs and skip SARIF upload. Downloadable SARIF/JSON artifacts are still attached to the workflow run, and status checks still block merging if policy thresholds are violated.

## Gitleaks Reports a False Positive or Rotated Secret

1. **If the secret is real:** Revoke and rotate it immediately. Removing it from the latest commit alone does **not** remove it from Git history.
2. **If it is a verified false positive:** Add a narrow, documented `.gitleaks.toml` allowlist rule in your repository rather than disabling `fail_on_secrets`.

## Trivy Fails on Unfixed or Accepted CVEs

1. Check the `trivy-security-report` or `trivy-dependency-report` artifact for the CVE ID, package, and fixed version.
2. Upgrade the affected dependency whenever a fix exists.
3. For temporary exceptions, add the CVE ID with a reason, owner, and expiration date to `.trivyignore`.
4. For gradual onboarding of legacy repositories, temporarily raise `max_high_vulnerabilities` in your caller workflow `with:` block.

## `actionlint` Fails on Workflow Changes

Run `actionlint` locally before pushing:
```bash
actionlint -color
```
Common causes include mismatched expression types, deprecated runner labels, or referencing outputs from skipped jobs.

## Semgrep Cannot Download Rulesets

Ensure the runner has outbound HTTPS access to `semgrep.dev` and that ruleset names in `semgrep_configs` are valid open-source registry entries (e.g. `p/security-audit`, `p/owasp-top-ten`, `p/secrets`). No Semgrep Cloud token is required.

## Code Quality Job Fails Because `npm run lint` or `pytest` Fails

The pipeline only executes linters/tests that are already configured in the repository. Run the same command locally to reproduce and fix the failure.
