# Supported Languages & Automatic Detection

The pipeline inspects repository files and manifests before installing any language toolchain. Missing languages are marked **`skipped`** in job summaries—never falsely reported as passed.

| Language / Format | Detection Signal | Security & Lint Tools | Quality / Build / Test Tools | Dependency Audit |
| :--- | :--- | :--- | :--- | :--- |
| JavaScript / TypeScript / React / Node.js | `package.json` (lockfiles for audit) | Semgrep, Gitleaks, Trivy | ESLint (if configured), `build`/`test` scripts (if defined) | Trivy, `npm audit` |
| Python | `*.py`, `pyproject.toml`, `requirements*.txt` | Semgrep, Gitleaks, Trivy | Ruff, `pytest` (if tests & config exist) | Trivy, `pip-audit` |
| Java / Kotlin | `pom.xml`, `build.gradle`, `build.gradle.kts` | Semgrep, Gitleaks, Trivy | Maven/Gradle compile & test, Checkstyle/SpotBugs (if configured) | Trivy |
| Go | `go.mod` | Semgrep, Gitleaks, Trivy | `go vet`, `go build`, `go test` (if `*_test.go` exists) | Trivy, `govulncheck` |
| Rust | `Cargo.toml` (`Cargo.lock` for audit) | Semgrep, Gitleaks, Trivy | `cargo clippy`, `cargo build`, `cargo test` | Trivy, `cargo-audit` |
| PHP | `composer.json`, `*.php` (`composer.lock` for audit) | Semgrep, Gitleaks, Trivy | `php -l`, `phpcs` (if configured), `phpunit` (if configured) | Trivy, `composer audit` |
| C# / .NET | `*.csproj`, `*.sln` | Semgrep, Gitleaks, Trivy | `dotnet format --verify-no-changes`, `dotnet build`, `dotnet test` (if test SDK present) | Trivy, `dotnet list package --vulnerable` |
| C / C++ | `*.c`, `*.cc`, `*.cpp`, `*.cxx`, `CMakeLists.txt` | Semgrep, Gitleaks, Trivy | `cppcheck` | Trivy |
| Shell scripts | `*.sh`, `*.bash` | ShellCheck, Gitleaks | ShellCheck | n/a |
| Docker | `Dockerfile`, `Dockerfile.*`, `*.Dockerfile` | Hadolint, Trivy (`misconfig`) | Hadolint | Trivy |
| GitHub Actions | `.github/workflows/*.yml`, `*.yaml` | `actionlint`, YAML check | `actionlint` | Dependabot |
| YAML / JSON configs | `*.yml`, `*.yaml`, `*.json` | Python `yaml.safe_load_all` / `json.load`, Gitleaks | Syntax validation | n/a |

## Notes

- All tools used are free and open-source.
- Sub-directory monorepos without root manifests still get full Gitleaks, Semgrep, and Trivy scanning.
