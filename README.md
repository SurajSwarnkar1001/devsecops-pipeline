# GitHub Automated Code Review & Security Pipeline (Free DevSecOps)

A production-ready, reusable GitHub Actions DevSecOps pipeline that automatically scans source code, detects exposed secrets, audits dependencies, validates IaC/configuration files, and checks code quality across multiple programming languages — built **100% with free, open-source tools** and **zero paid SaaS dependencies or API keys**.

## Architecture

```mermaid
flowchart TD
    T["Triggers: push / pull_request / schedule / workflow_dispatch"] --> SEC["security-review.yml"]
    T --> AUD["dependency-audit.yml"]
    T --> QUA["code-quality.yml"]

    SEC --> RSEC["reusable-security.yml"]
    AUD --> RAUD["reusable-dependency-audit.yml"]
    QUA --> RQUA["reusable-quality.yml"]

    RSEC --> D1["Detect Targets"]
    D1 --> G["Gitleaks (Full History + .env check)"]
    D1 --> SG["Semgrep (Open-Source Rulesets)"]
    D1 --> TR["Trivy (vuln / secret / misconfig)"]
    D1 --> IAC["actionlint / ShellCheck / Hadolint / YAML+JSON"]
    G & SG & TR & IAC --> S1["Security Summary + SARIF + Artifacts"]

    RAUD --> D2["Detect Manifests"]
    D2 --> TRD["Trivy Dependencies"]
    D2 --> ECO["npm / pip-audit / govulncheck / cargo / composer / dotnet"]
    TRD & ECO --> S2["Dependency Audit Summary + SARIF + Artifacts"]

    RQUA --> D3["Detect Languages"]
    D3 --> L["Conditional Linting, Build & Tests"]
    L --> S3["Code Quality Summary"]
```

## Key Features

- **100% Free & Open Source:** Uses GitHub Actions and open-source CLIs (Gitleaks CLI, Semgrep OSS, Trivy, ShellCheck, Hadolint, actionlint, Ruff, ESLint, etc.) — no license keys required for personal accounts or organizations.
- **One-File Integration:** Target repositories only need **one single workflow file** (`.github/workflows/devsecops.yml`) on `main`. You do **not** need to modify any source code files.
- **Reusable Architecture:** Core logic lives in `workflow_call` templates (`reusable-security.yml`, `reusable-dependency-audit.yml`, `reusable-quality.yml`).
- **Automatic Language Detection:** Inspects manifests first and runs only applicable checks, avoiding unnecessary toolchain installs and wasted runner minutes.
- **SHA-Pinned Actions & Checksum Verification:** Every third-party GitHub Action is pinned to a verified full 40-character commit SHA. Gitleaks and `actionlint` binaries are verified via SHA-256 checksums.
- **Fork PR Safe:** Uses `pull_request` (never `pull_request_target`), never exposes secrets to untrusted PRs, and skips SARIF uploads automatically on forks while preserving downloadable artifacts and blocking checks.
- **Accurate Reporting:** Skipped checks are clearly marked `skipped` — never misrepresented as `passed`.

## Supported Languages & Formats

JavaScript, TypeScript, React, Node.js, Python, Java, Kotlin, Go, Rust, PHP, C#/.NET, C/C++, Shell scripts, Dockerfiles, GitHub Actions workflows, and YAML/JSON config files.

See [`docs/supported-languages.md`](docs/supported-languages.md) for exact detection rules and tools per ecosystem.

## Tools & Responsibilities

| Tool | Responsibility | License / Cost |
| :--- | :--- | :--- |
| **Gitleaks CLI** (`v8.30.1`) | Secret scanning across full Git history (redacted output) + tracked `.env` check | MIT (Free) |
| **Semgrep OSS** | SAST for SQLi, XSS, unsafe deserialization, OWASP Top 10 & security bugs | LGPL-2.1 (Free) |
| **Trivy** (`v0.36.0` action) | Dependency vulnerabilities, secrets, and Docker/IaC misconfigurations | Apache-2.0 (Free) |
| **ShellCheck** | Static analysis for `.sh` / `.bash` scripts | GPL-3.0 (Free) |
| **Hadolint** (`v3.5.0` action) | Dockerfile linting and best practices | GPL-3.0 (Free) |
| **actionlint** (`v1.7.12`) | GitHub Actions workflow syntax and expression validation | MIT (Free) |
| **Language Auditors** | `npm audit`, `pip-audit`, `govulncheck`, `cargo-audit`, `composer audit`, `dotnet list package --vulnerable` | Free / OSS |
| **Language Linters** | ESLint, Ruff, Checkstyle/SpotBugs, `go vet`, Clippy, PHP_CodeSniffer, `dotnet format`, `cppcheck` | Free / OSS |
| **Dependabot** | Weekly automated PRs (template in `examples/dependabot.yml`) | Free on GitHub |

## Repository Structure

```text
.github/
  workflows/
    security-review.yml           # Entrypoint: push / PR / weekly / manual
    code-quality.yml              # Entrypoint: push / PR / weekly / manual
    dependency-audit.yml          # Entrypoint: push / PR / weekly / manual
    reusable-security.yml         # Reusable workflow_call security pipeline
    reusable-quality.yml          # Reusable workflow_call quality pipeline
    reusable-dependency-audit.yml # Reusable workflow_call dependency audit
  dependabot.yml                  # Scoped to github-actions for this central repo
config/
  security-config.yml             # Reference policy & thresholds
docs/
  installation.md                 # Setup & branch protection guide
  configuration.md                # Full input & threshold reference
  supported-languages.md          # Detection rules & tool matrix
  troubleshooting.md              # Real setup issues & fixes
examples/
  caller-workflow.yml             # Drop-in integration example for other repos
  dependabot.yml                  # Full 10-ecosystem Dependabot template
.semgrepignore                    # SAST exclusion rules
.trivyignore                      # Documented vulnerability exception template
README.md
```

---

## Step-by-Step Setup Guide

### Option A: Use This Pipeline in Any Existing Repository (Recommended)

> **Do I need to edit every file in my repo?**
> **No.** You only create **one single file** on your `main` branch. It automatically scans the entire repository on every push, pull request, weekly schedule, and manual run.

#### Step 1: Create `.github/workflows/devsecops.yml`

In your target repository, create the file **exactly** at:

```text
.github/workflows/devsecops.yml
```

Paste the template from [`examples/caller-workflow.yml`](examples/caller-workflow.yml) and replace `<OWNER>/<REPO>@<COMMIT_SHA>` with the central pipeline repo and its full 40-character commit SHA:

```yaml
name: "DevSecOps Pipeline"

on:
  push:
    branches: ["main", "master"]
  pull_request:
    branches: ["main", "master"]
  schedule:
    - cron: "0 3 * * 1"
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read
  security-events: write

jobs:
  security:
    name: "Security Review"
    uses: <OWNER>/<REPO>/.github/workflows/reusable-security.yml@<COMMIT_SHA>
    with:
      fail_on_secrets: true
      fail_on_critical: true
      max_high_vulnerabilities: 0
      fail_on_semgrep_error: true
      upload_sarif: true

  dependency-audit:
    name: "Dependency Audit"
    uses: <OWNER>/<REPO>/.github/workflows/reusable-dependency-audit.yml@<COMMIT_SHA>
    with:
      fail_on_critical: true
      max_high_vulnerabilities: 0
      upload_sarif: true

  code-quality:
    name: "Code Quality"
    uses: <OWNER>/<REPO>/.github/workflows/reusable-quality.yml@<COMMIT_SHA>
    with:
      run_tests: true
      run_build: true
      fail_on_quality_error: true
```

> **Tip:** Always pin `<COMMIT_SHA>` to a full 40-character commit hash from the central repo (`git rev-parse HEAD`), not a mutable branch name like `@main`.

#### Step 2: Commit, Push, and Verify the First Run

Commit `.github/workflows/devsecops.yml` to `main`, then open the repository's **Actions** tab and confirm all three workflows run cleanly:
- **Security Review**
- **Dependency Audit**
- **Code Quality**

Open any completed run's **Summary** tab to see detected languages, secret counts, vulnerability severity counts, and exact `success` / `failure` / `skipped` statuses.

#### Step 3: Enable Branch Protection (Block Failing PRs)

Once the first run has completed at least once:

1. Go to **Settings → Branches → Branch protection rules** (or **Rules → Rulesets**).
2. Set **Branch name pattern** to `main` (or `master`).
3. Enable **Require a pull request before merging**.
4. Enable **Require status checks to pass before merging**.
5. Enable **Require branches to be up to date before merging**.
6. Search and select these three summary checks:
   - `Security Review / Security Summary`
   - `Dependency Audit / Dependency Audit Summary`
   - `Code Quality / Code Quality Summary`
7. Click **Create** / **Save changes**.

#### Step 4: (Optional) Add Dependabot for That Repo

Copy [`examples/dependabot.yml`](examples/dependabot.yml) to `.github/dependabot.yml` in the target repo, and **delete every `package-ecosystem` entry whose manifest does not exist in that repo**. Always keep `github-actions`.

*(Optional)* You can also copy `.semgrepignore` and `.trivyignore` if you want repository-specific exclusions.

---

### Option B: Host Your Own Copy of This Central Pipeline

1. Fork or clone this repository into a **public** GitHub repository (required for unlimited free runners and cross-repo `workflow_call` reuse).
2. Push to `main`:
   ```powershell
   git init
   git add .
   git commit -m "feat: add reusable free DevSecOps pipeline"
   git branch -M main
   git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
   git push -u origin main
   ```
3. Wait for the **Actions** tab to go green on `main`.
4. Copy the pinned commit SHA:
   ```powershell
   git rev-parse HEAD
   ```
5. Use `<YOUR_USERNAME>/<YOUR_REPO>` and that SHA in **Option A** above.

---

## Common Setup Pitfalls (Real Issues & Fixes)

These are real issues encountered during live GitHub Actions setup and how to avoid them:

| Problem | Cause | Fix |
| :--- | :--- | :--- |
| **Dependabot shows red errors for `npm`, `pip`, `docker`, `maven`, etc.** | `.github/dependabot.yml` lists ecosystems whose manifest files (`package.json`, `requirements.txt`, `Dockerfile`, etc.) do not exist in the repo. | Keep only the ecosystems that actually exist in that repo (this central repo keeps only `github-actions`; the full 10-ecosystem template is in [`examples/dependabot.yml`](examples/dependabot.yml)). |
| **Required status checks don't show up in Branch Protection search** | GitHub only lists status checks that have executed at least once on the repository. | Run `.github/workflows/devsecops.yml` at least once first, then refresh Branch Protection settings and search again. |
| **Semgrep fails with `ERROR` on workflow YAML files** | Using `${{ ... }}` directly inside `run:` shell commands triggers Semgrep's `run-shell-injection` rule. | Pass all GitHub Actions expressions via step-level `env:` variables and reference `$VAR` inside `run:`. |
| **Trivy fails with exit code 1 even with `exit-code: "0"`** | The `reports/` output folder does not exist before `trivy-action` tries to write `reports/trivy.json`. | Always run `mkdir -p reports` in a step before `aquasecurity/trivy-action`. |
| **`actionlint` fails on `ubuntu-latest` even though it passed locally** | On Linux runners, `actionlint` automatically runs `shellcheck` on every `run:` block; warnings like `SC2129` (multiple `echo ... >> file` redirects) fail the job. | Group consecutive writes into `{ echo ...; echo ...; } >> "$GITHUB_OUTPUT"`. |
| **Caller workflow ignores `false` on manual `workflow_dispatch`** | Writing `A && B \|\| true` turns `true && false \|\| true` into `true`. | Use `github.event_name != 'workflow_dispatch' \|\| inputs.<flag>` instead. |
| **Wrong workflow file path/name** | Naming the file `decsecops.yml` or putting it outside `.github/workflows/`. | Exact path must be `.github/workflows/devsecops.yml`. |
| **SARIF upload fails on fork PRs** | GitHub automatically downgrades `GITHUB_TOKEN` to read-only on fork PRs. | Already handled: workflows detect fork PRs, skip SARIF upload, still attach artifacts, and still block failing PRs. |

---

## Required Permissions

- **Top-level default:** `contents: read` (least privilege).
- **Security & Dependency Audit workflows:** `security-events: write` (strictly for uploading SARIF reports to GitHub Code Scanning; automatically downgraded to read-only by GitHub on fork PRs).
- **Code Quality workflow:** `contents: read` only.

## Interpreting Scan Reports

- **Job Summaries:** Every workflow publishes a Markdown summary table under the workflow run's **Summary** tab with counts by severity and exact job outcomes (`success`, `failure`, `skipped`).
- **Artifacts:** Detailed JSON and SARIF outputs are attached for 14 days (`gitleaks-report`, `semgrep-report`, `trivy-security-report`, `trivy-dependency-report`).
- **Code Scanning Alerts:** On public repos (or private repos with GHAS), SARIF results appear under **Security → Code scanning alerts**.

## Free Usage & GitHub Actions Limits

- **Public repositories:** Standard GitHub-hosted runners (`ubuntu-latest`) are **free and unlimited** for public repositories.
- **Private repositories:** GitHub Free includes 2,000 runner minutes/month; concurrency cancellation on PRs and conditional language detection minimize usage.

## Security Limitations

- Static analysis cannot guarantee the absence of all business-logic or runtime vulnerabilities.
- On private repositories without GitHub Advanced Security, SARIF upload to Code Scanning is unavailable (`continue-on-error: true` ensures workflow artifacts remain accessible).
- Pinning to full SHAs protects against tag hijacking; Dependabot keeps those SHAs updated weekly.
- Tracked secrets found in Git history must always be rotated immediately—deleting the file in a new commit is insufficient.

## Troubleshooting

See [`docs/troubleshooting.md`](docs/troubleshooting.md) for detailed fixes for Dependabot, Semgrep, Trivy, `actionlint`, `shellcheck`, Gitleaks, SARIF, and Branch Protection issues.
