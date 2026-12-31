# Installation & Setup Guide

This guide explains how to host this reusable DevSecOps pipeline in a central GitHub repository and integrate it into any number of public (or private) repositories.

## 1. Host the Central Pipeline Repository

1. Create a public GitHub repository (e.g. `your-org/devsecops-pipeline`).
2. Push all files from this project to the `main` branch.
3. Record the full 40-character commit SHA of your release commit:
   ```bash
   git rev-parse HEAD
   ```
   Using a full commit SHA in caller workflows prevents unexpected changes or supply-chain tampering.

## 2. Integrate Into a Target Repository

1. Copy [`examples/caller-workflow.yml`](../examples/caller-workflow.yml) to `.github/workflows/devsecops.yml` in the target repository.
2. Replace `<OWNER>/<REPO>@<COMMIT_SHA>` with your central repository and pinned commit SHA.
3. Optionally copy `.semgrepignore`, `.trivyignore`, and [`examples/dependabot.yml`](../examples/dependabot.yml) (keeping only the ecosystems that exist in that repo) into the target repository.
4. Commit and push to trigger the first run.

## 3. Configure Branch Protection (PR Blocking)

The pipeline never auto-merges pull requests. To block merging when mandatory checks fail:

1. Open the target repository on GitHub: **Settings → Branches → Branch protection rules** (or **Rules → Rulesets**).
2. Add a rule targeting `main` (and `master` if used).
3. Enable **Require a pull request before merging**.
4. Enable **Require status checks to pass before merging**.
5. Search and select the summary jobs as required checks:
   - `Security Review / Security Summary`
   - `Dependency Audit / Dependency Audit Summary`
   - `Code Quality / Code Quality Summary`
   *(Exact names include the caller job prefix shown in GitHub's status check picker after the first run.)*
6. Enable **Require branches to be up to date before merging**.
7. Save changes.

## 4. Enable Code Scanning (SARIF)

On **public GitHub repositories**, GitHub Code Scanning is free and enabled automatically when a workflow with `security-events: write` uploads SARIF files via `github/codeql-action/upload-sarif`.

- Findings appear under the repository's **Security → Code scanning alerts** tab.
- On **fork pull requests**, GitHub automatically downgrades `GITHUB_TOKEN` to read-only. Our workflows detect fork PRs and skip SARIF upload safely while still uploading downloadable report artifacts and enforcing pass/fail checks.
- On **private repositories without GitHub Advanced Security**, set `upload_sarif: false` or rely on the uploaded workflow artifacts (`gitleaks-report`, `semgrep-report`, `trivy-security-report`, `trivy-dependency-report`).
