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
- **Reusable Architecture:** Core logic lives in `workflow_call` templates (`reusable-security.yml`, `reusable-dependency-audit.yml`, `reusable-quality.yml`) so other repositories call a single central pipeline.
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
| **Dependabot** | Weekly automated PRs for 10 ecosystems (`.github/dependabot.yml`) | Free on GitHub |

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
  dependabot.yml                  # Weekly updates for 10 ecosystems
config/
  security-config.yml             # Reference policy & thresholds
docs/
  installation.md                 # Setup & branch protection guide
  configuration.md                # Full input & threshold reference
  supported-languages.md          # Detection rules & tool matrix
  troubleshooting.md              # Common issues & fixes
examples/
  caller-workflow.yml             # Drop-in integration example for other repos
.semgrepignore                    # SAST exclusion rules
.trivyignore                      # Documented vulnerability exception template
README.md
```

## Quick Integration Into Another Repository

Copy [`examples/caller-workflow.yml`](examples/caller-workflow.yml) to `.github/workflows/devsecops.yml` in your target repository and replace `<OWNER>/<REPO>@<COMMIT_SHA>` with this repository and a pinned commit SHA:

```yaml
permissions:
  contents: read
  security-events: write

jobs:
  security:
    uses: <OWNER>/<REPO>/.github/workflows/reusable-security.yml@<COMMIT_SHA>
    with:
      fail_on_secrets: true
      fail_on_critical: true
      max_high_vulnerabilities: 0
```

See [`docs/installation.md`](docs/installation.md) for branch protection rules and Code Scanning setup.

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

See [`docs/troubleshooting.md`](docs/troubleshooting.md) for solutions to common SARIF, Gitleaks, Trivy, Semgrep, and linter issues.
