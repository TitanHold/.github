# Contributing to TitanHold

Thank you for your interest in contributing to TitanHold open-source projects.

Before opening a pull request, review our organization-wide standards in **[`docs/LANGUAGE_STANDARDS.md`](docs/LANGUAGE_STANDARDS.md)** and our cross-project security architecture reference in **[`docs/HARDENING_PLAYBOOK.md`](docs/HARDENING_PLAYBOOK.md)**.

## Prerequisites: Git SHA-256 Repositories

All repositories under `TitanHold` use Git's **SHA-256 object format** (64-character commit/object hashes).

- **Required Git version:** Git **2.41 or newer** (`git --version`).
- Git detects the SHA-256 object format automatically on `git clone`.
- Do not attempt to push commits from an existing SHA-1 clone into a `TitanHold` SHA-256 remote; always clone fresh from `https://github.com/TitanHold/<repo>.git`.

## Pull Request Workflow

1. Fork the target repository and create a topic branch from `main`.
2. Ensure all edited text files use **BOM-free UTF-8** and **Unix LF (`\n`)** line endings, with no hardcoded personal workstation paths.
3. Run the relevant pre-PR checks below before opening a PR.
4. Do not commit secrets, credentials, proprietary corpora, keystores, or unverified binary blobs.
5. Reference any related issue in your PR description and explain how the change was verified.

## Per-Language Pre-PR Checklists

See [`docs/LANGUAGE_STANDARDS.md`](docs/LANGUAGE_STANDARDS.md) for full details and configuration examples.

- **Rust:** `cargo fmt --all -- --check`, `cargo clippy --locked --workspace --all-targets -- -D warnings`, `cargo nextest run --locked --workspace` (or `cargo test --locked --workspace`), `cargo deny --locked check`, and `cargo vet check --locked` (where `supply-chain/` is configured).
- **Python:** `py_compile` syntax check, `ruff check .`, `ruff format --check .`, `mypy .` / Pyright (where configured), `pytest` or `python -O -m unittest`, `uv sync --frozen` / `pip-audit` for third-party deps (leaving frozen GPU training holds untouched).
- **TypeScript:** `npm ci --ignore-scripts` or `bun install --frozen-lockfile --ignore-scripts`, `tsc --noEmit`, `npm audit --audit-level=moderate` / `bun audit`, Biome / Oxlint / ESLint, test suite (`vitest` / `node --test` / `bun test`), and `wrangler deploy --dry-run` / `cf deploy --dry-run` for Workers.
- **JavaScript:** `node --check`, `node --test`, Biome / Oxlint (and `checkJs` where configured); static-site scripts must be externalized under `assets/js/` with zero unsafe DOM sinks (`innerHTML`, `eval`, `new Function`).
- **Go:** `gofmt -l .` (must be empty), `go vet ./...`, `golangci-lint run`, `go test -race -count=1 ./...`, `govulncheck ./...`, `gosec ./...`, and `CGO_ENABLED=0` static build check.
- **Kotlin / Android:** `./gradlew testDebugUnitTest`, `./gradlew lintDebug` (with `abortOnError = true`), Detekt & ktlint (where configured), `./gradlew assembleRelease bundleRelease` (R8 enabled), and centralized `gradle/libs.versions.toml` pins.
- **PowerShell & Shell:** `Invoke-ScriptAnalyzer -Settings PSScriptAnalyzerSettings.psd1 -EnableExit` on PS 5.1 & 7+, PS 5.1 AST/BOM compatibility check, Pester v5 / repo test scripts, `shellcheck` (`-s sh` for POSIX/BusyBox), and `shfmt -d`.
- **HCL (Terraform / Packer) & Templates:** `terraform fmt -check -recursive`, `terraform init -backend=false` + `terraform validate`, `tflint`, `trivy config`, `packer fmt -check`, `packer validate -syntax-only`, and cloud-init template validation.
- **Docker / Containerfiles:** `@sha256:` OCI digest-pinned base images, non-root `USER`, `.dockerignore`, `hadolint`, and `trivy image` / `trivy config`.
- **SQL (PostgreSQL vs. D1 SQLite):** `plpgsql_check`, `squawk`, and `sqlfluff --dialect postgres` for PostgreSQL/PLpgSQL; `sqlfluff --dialect sqlite` and sequential clean-room migration replay for Cloudflare D1 SQLite.
- **C / C++:** Compile with `-Wall -Wextra -Werror -Wshadow -Wformat=2 -fsanitize=address,undefined`, run `clang-tidy` and `clang-format --dry-run --Werror` on repository-owned non-patch sources only (never reformat upstream `*.patch` files), and run libFuzzer harnesses.
- **Static HTML / CSS (Cloudflare Pages):** Confirm zero `_worker.js`, `wrangler.*`, or `functions/`, externalized CSS/JS, strict self-only `_headers` CSP without `'unsafe-inline'`, `vnu`/HTMLHint + `Stylelint`, and repository site verifier scripts.
- **GitHub Actions Workflows:** Pin all `uses:` to 40-char SHA-1 (or 64-char SHA-256 for `TitanHold/.github/`), set `permissions: contents: read` and `persist-credentials: false`, and ensure `zizmor` passes cleanly.

## Licensing

Contributions are accepted under the license specified in each repository's `LICENSE` file (`Apache-2.0` or `MIT`).
