# TitanHold Organization Language & CI Standards

This handbook defines the cross-repository code quality, static analysis, supply-chain security, and CI baseline across all **12 active technology families** in the `TitanHold` GitHub organization, plus GitHub Actions workflow hardening.

All repositories use **Git SHA-256 object format** (`git --version` >= 2.41), **BOM-free UTF-8**, and **Unix LF (`\n`)** line endings.

---

## 1. Rust

- **Memory safety & lints:**
  - Default pure-logic, parser, CLI, and server crates to `#![forbid(unsafe_code)]`.
  - Enforce workspace/crate lints: `unsafe_op_in_unsafe_fn = "deny"`, `unused_must_use = "deny"`, and Clippy `undocumented_unsafe_blocks = "deny"`, `multiple_unsafe_ops_per_block = "deny"`, `ptr_as_ptr = "deny"`, `borrow_as_ptr = "deny"`, and `cast_possible_truncation = "warn"`.
  - Document every required `unsafe` block/fn/trait with a `// SAFETY:` invariant comment and wrap acquire/release FFI resources in RAII `Drop` guards.
- **Formatting, linting & tests:**
  - `cargo fmt --all -- --check`
  - `cargo clippy --locked --workspace --all-targets -- -D warnings`
  - `cargo nextest run --locked --workspace` (or `cargo test --locked --workspace`)
- **Supply-chain & deep verification:**
  - `cargo deny --locked check` (`deny.toml`: advisories, bans, licenses, sources).
  - `cargo vet check --locked` (`supply-chain/`) on standalone security-critical workspaces.
  - Property testing (`proptest`), Miri (`MIRIFLAGS="-Zmiri-tree-borrows -Zmiri-disable-isolation"`), Kani bounded model checking (`v1.1` for `Cargo.lock` v4), and scheduled `cargo-mutants` where configured.

## 2. Python

- **Linting & formatting:** Standardize on Ruff (`[tool.ruff]`) with `select = ["E", "F", "I", "UP", "B", "SIM", "RUF", "S", "PT", "PERF"]`, gating CI with `ruff check .` and `ruff format --check .` (using `S` / `bandit` security rules on automation scripts).
- **Static typing:** Enable `[tool.mypy] strict = true` (or Pyright strict mode) for maintained packages and tools.
- **Lockfiles & auditing:** Commit `uv.lock` (`uv sync --frozen` / `uv run --offline`) and run `pip-audit` on repositories with third-party Python dependencies. Respect documented hardware/VRAM compatibility holds (such as frozen GPU training lockfiles backed by compensating offline/allowlist controls).
- **Testing & isolation:**
  - Configure `pytest` with `--strict-markers --strict-config --import-mode=importlib`, `xfail_strict = true`, and branch coverage (`[tool.coverage.report] branch = true`).
  - Use `hypothesis` property testing for parsers and converters.
  - Run `py_compile` (`doraise=True`), `python -I` (isolated mode) for untrusted-corpus scripts, `python -O -m unittest` on stdlib verifiers, and `-W error::ResourceWarning`.

## 3. TypeScript

- **Compiler strictness:** Enable `strict: true`, `noUncheckedIndexedAccess: true`, `noImplicitOverride: true`, `verbatimModuleSyntax: true`, and `noFallthroughCasesInSwitch: true` in `tsconfig.json`.
- **Mandatory CI typecheck:** Run `tsc --noEmit` (or `bun run typecheck`) in CI on every TypeScript repository without exception.
- **Lockfiles, lifecycle safety & audits:**
  - Install via `npm ci --ignore-scripts` (with explicit `allowScripts` allowlists when needed) or `bun install --frozen-lockfile --ignore-scripts`.
  - Gate CI on `npm audit --audit-level=moderate` or `bun audit --audit-level=moderate`.
- **Static linting & Workers verification:**
  - Adopt **Biome** (`biome check`) or **Oxlint + ESLint flat config (`typescript-eslint` `recommendedTypeChecked`)** enforcing `@typescript-eslint/no-floating-promises`.
  - For Cloudflare Workers, keep `wrangler types` synced and run `wrangler deploy --dry-run` (or `cf deploy --dry-run`) in CI.
  - Use `vitest` for complex Workers/React suites and `node --test` / `bun test` for zero-dep runtimes.

## 4. JavaScript

- **Zero-dependency ESM modules:** Declare `"type": "module"` and explicit `"engines"`, run `node --check` and cross-OS `node --test` matrices, verify manifest/version parity, and add a dev-only `tsconfig.json` (`"allowJs": true, "checkJs": true, "noEmit": true`) plus Biome/Oxlint.
- **Client-side site scripts:** Externalize all scripts into `assets/js/*.js` (zero inline `<script>` blocks), lint with Biome/Oxlint, test helpers with `node --test`, and enforce automated DOM-sink bans forbidding `innerHTML`, `outerHTML`, `document.write`, `eval`, `new Function`, and `setAttribute('on*'|'style')`.

## 5. Go

- **Formatting & vet:** Fail CI on non-empty `gofmt -l .`, run `go vet ./...`, and verify modules with `go mod verify`.
- **Linting, race testing & security:** Run `golangci-lint run` (`.golangci.yml` with `errcheck`, `govet`, `staticcheck`, `ineffassign`, `unused`, `bodyclose`, `errorlint`, `nilerr`), `go test -race -count=1 ./...`, `govulncheck ./...`, and `gosec -severity medium -confidence high ./...`.
- **Builds, fuzzing & templates:** Build release binaries with `CGO_ENABLED=0 -trimpath`, add native `testing.F` fuzz targets (`go test -fuzz`) for network/parser inputs, and parse `text/template` templates with `.Option("missingkey=error")`.

## 6. Kotlin / Android (Gradle)

- **Centralized & verified dependencies:** Pin all Gradle plugins and libraries in `gradle/libs.versions.toml` and maintain `gradle/verification-metadata.xml` SHA-256 checksums.
- **R8 & release hygiene:** Enable `isMinifyEnabled = true`, `isShrinkResources = true`, and `dependenciesInfo { includeInApk = false; includeInBundle = true }`; preserve required crash/serializer metadata in `proguard-rules.pro` and forbid committed keystores.
- **Static analysis & tests:** Configure Android Lint with `checkReleaseBuilds = true`, `abortOnError = true`, and `warningsAsErrors = true`; run **Detekt**, **ktlint**, `./gradlew testDebugUnitTest` (Robolectric), Jetpack Compose UI tests, and `java-kotlin` CodeQL.

## 7. PowerShell & POSIX / Bash Shell

- **PowerShell (`5.1` + `7.4` compatibility):**
  - Ship `PSScriptAnalyzerSettings.psd1` targeting `5.1` and `7.4` (`PSUseCompatibleSyntax`, `PSAvoidUsingCmdletAliases`, `PSAvoidUsingPlainTextForPassword`, `PSAvoidUsingConvertToSecureStringWithPlainText`) and run `Invoke-ScriptAnalyzer -EnableExit` under both Windows PowerShell 5.1 and PowerShell 7+.
  - Enforce an automated AST/BOM guard rejecting UTF-8 BOMs and PowerShell 7+-only syntax (`??`, `&&`, `||`, ternary `?:`).
  - Use `Set-StrictMode -Version Latest`, validate module manifests (`Test-ModuleManifest`), write BOM-free UTF-8 explicitly, and standardize unit tests on **Pester v5**.
- **POSIX `sh` & Bash:**
  - Start Bash scripts with `set -euo pipefail` and POSIX/BusyBox scripts with `set -eu`.
  - Run `shellcheck` across all `.sh` files (`-s sh` for POSIX/BusyBox targets) and `shfmt -d` for deterministic formatting and LF line endings.

## 8. HCL (Terraform / Packer) & Templates

- **Terraform:** Run `terraform fmt -check -recursive`, `terraform init -backend=false` + `terraform validate`, `tflint` (with provider rulesets), and `trivy config` in CI. Enforce private DB networking, TLS-only connections, PITR, KMS-encrypted secrets, and `deletion_protection = true`.
- **Packer & cloud-init:** Run `packer fmt -check` and `packer validate -syntax-only` on `*.pkr.hcl` templates, and validate `*.yaml.tmpl` cloud-init templates after substituting stub placeholders.

## 9. Docker & Containerfiles

- **Digest-pinned multi-stage builds:** Pin every base image in `Dockerfile`, `Containerfile`, and `compose.yaml` to a verified OCI `@sha256:` digest (never floating tags).
- **Least privilege & hygiene:** Run as an explicit non-root numeric `USER`, define `HEALTHCHECK`, commit `.dockerignore` (excluding `.git/`, `target/`, secrets), and harden Compose stacks (`no-new-privileges:true`, internal DB networks, `127.0.0.1` binds).
- **Linting, scanning & attestations:** Run `hadolint` on Dockerfiles/Containerfiles, `trivy image` / `trivy config` in CI, runtime smoke tests (`Config.User`, health endpoint), and Buildx `--sbom=true --provenance=true` on release images.

## 10. SQL (PostgreSQL / PLpgSQL vs. Cloudflare D1 SQLite)

Keep dialect-specific tooling strictly separated:

- **PostgreSQL + PLpgSQL:** Run `plpgsql_check` (`plpgsql_check_function(...)`) during PostgreSQL integration tests, `squawk` in CI to block table-locking migrations and non-`CONCURRENTLY` indexes, and `sqlfluff lint --dialect postgres`.
- **Cloudflare D1 SQLite:** Lint with `sqlfluff lint --dialect sqlite` (do not run PostgreSQL-only analyzers on D1), verify clean-room sequential replay (`0001..latest`) in CI, and use `INSERT ... ON CONFLICT DO UPDATE` rather than `INSERT OR REPLACE` on FTS5-indexed tables.

## 11. C / C++

- **Compiler warnings & sanitizers:** Build repository-owned C/C++ sources and harnesses with `-Wall -Wextra -Werror -Wshadow -Wformat=2 -O1 -g -fno-omit-frame-pointer` (plus `-Wstrict-prototypes` for C, `-std=c++17` for C++) and execute tests under `-fsanitize=address,undefined` (ASan + UBSan).
- **Fuzzing & static analysis:** Run `clang`/`clang++` `-fsanitize=fuzzer,address,undefined` harnesses in CI and nightly jobs (with periodic `libFuzzer -merge=1` corpus minimization), and run `clang-tidy` (`.clang-tidy`: `bugprone-*`, `cert-*`, `clang-analyzer-*`, `security-*`) against `compile_commands.json`.
- **Formatting boundary:** Run `clang-format --dry-run --Werror` only on repository-owned non-patch C/C++ files. **Never reformat upstream `*.patch` files** whose hunk context must match upstream sources verbatim.

## 12. Static HTML / CSS (Pure-Static Cloudflare Pages)

- **Zero edge runtime code:** Pure-static Pages repositories must contain **zero** `_worker.js`, `wrangler.*`, or `functions/` directories (asserted in CI).
- **Externalized assets & strict `_headers` CSP:** Externalize all CSS (`assets/css/`) and JS (`assets/js/`). Enforce self-only CSP without `'unsafe-inline'`, plus `style-src-attr 'none'`, `script-src-attr 'none'`, `object-src 'none'`, `frame-ancestors 'none'`, `COOP: same-origin`, HSTS `preload`, and `X-Robots-Tag: noindex, nofollow` on `*.pages.dev`.
- **Validation & staging:** Run **Nu Html Checker (`vnu`)** or **HTMLHint** on HTML, **Stylelint** on CSS, Python site verifiers (`python -O`), and deploy exclusively from an explicit allowlist staging directory.

---

## 13. GitHub Actions Workflow Security

Every workflow under `.github/workflows/` and `.github/workflow-templates/` must follow these controls:

1. **SHA-pinned action references:**
   - External actions: full **40-character SHA-1** commit hash with a trailing version comment (e.g., `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7`).
   - `TitanHold/.github/` reusable workflows: full **64-character SHA-256** commit hash.
2. **SHA-256 Git checkout & credential isolation:** Use `actions/checkout@v7` (required for SHA-256 Git repositories) with `persist-credentials: false`.
3. **Least-privilege permissions & resource guards:** Declare `permissions: contents: read` at workflow level (elevating per job only when strictly required), set `timeout-minutes` on every job, and configure `concurrency` cancellation.
4. **Static workflow auditing (`zizmor`):** Run `zizmorcore/zizmor-action` pinned by 40-char SHA with `advanced-security: false`, `annotations: true`, and `online-audits: false` so audits work deterministically across both public and private repositories without requiring `security-events: write`.
