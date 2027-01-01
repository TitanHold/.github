# TitanHold Organization Language & CI Standards

This handbook defines the cross-repository code quality, static analysis, supply-chain security, **post-quantum cryptographic (PQC) baseline**, and CI baseline across all **12 active technology families** in the `TitanHold` GitHub organization, plus GitHub Actions workflow hardening. For a shareable cross-project/cross-organization overview covering PQC, formal verification, safe local desktop UIs, repository governance, and sovereign CI portability, see **[`docs/HARDENING_PLAYBOOK.md`](HARDENING_PLAYBOOK.md)**.

All repositories use **Git SHA-256 object format** (`git --version` >= 2.41), **BOM-free UTF-8**, and **Unix LF (`\n`)** line endings.

---

## Cryptographic Baseline (Dec 30, 2026 USG/NIST PQC & `>= P-384`)

Aligned with the **Dec 30, 2026 USG Follow-Up Joint Statement on Post-Quantum Cryptography** (NSA Article 4687735, ODNI/ONCD/NSA/CISA/NIST) and **NIST Dec 2026 Cryptographic Algorithm Transitions**:

### Transition Schedule & Algorithm Classification

| Tier | Algorithms & Curves | Policy & Cutoff |
|---|---|---|
| **Prioritized Post-Quantum (PQC)** | **FIPS 203 `ML-KEM`** (TLS 1.3 hybrid `X25519MLKEM768` `0x11ec` / `SecP384r1MLKEM1024` `0x11ed`; OpenSSH `mlkem768x25519-sha256`), **FIPS 204 `ML-DSA`** (`ML-DSA-87` Category 5 / `ML-DSA-65`), **FIPS 205 `SLH-DSA`** (stateless hash-based signatures) | Required target for key establishment, OTA/catalog/envelope signing, and identity tokens; prefer hybrid PQC + `>= P-384` or pure `ML-DSA-87`. |
| **Acceptable Classical Interim Bridges** | `ECDSA` / `ECDH` on **`P-384`** (`secp384r1`, `ES384`) and **`P-521`** (`secp521r1`, `ES512`); **`RSA-3072` / `RSA-4096`+** (`RS384`; TitanHold firmware/OTA minimum **`RSA-4096`**) | Permitted as interim classical bridges and hybrid companions **through Dec 31, 2028**. |
| **Deprecated Immediately** | `< 384`-bit curves: `ECDH P-256` (`secp256r1`), `ECDSA P-256` (`ES256`), `Ed25519` (`EdDSA`), standalone classical `X25519` (without `ML-KEM`) | **Disallowed for new use after Dec 31, 2027.** Legacy verification only when explicitly opt-in or required for backward-compatible verification of existing artifacts. |

### Per-Language & Protocol Implementation Rules

- **Rust (`fips203`, `fips204`, `p384`, `ring`, `rustls`):**
  - Keep `#![forbid(unsafe_code)]` and Miri Tree Borrows compatibility by using pure-Rust PQC crates (`fips203 >= 0.5.0`, `fips204 >= 0.5.1`, `p384 >= 0.14.0`, and `ring` for `P-384` where already present). Avoid non-pure-Rust C/assembly wrappers (such as `rustls-post-quantum` pulling in `aws-lc-sys`).
  - Under strict Miri isolation (`MIRIFLAGS="-Zmiri-tree-borrows"` without `-Zmiri-disable-isolation`), test `ML-KEM` / `ML-DSA` share encoding and roundtrips deterministically via `keygen_from_seed` / `encaps_from_seed`, gating `OsRng` or C/asm FFI tests with `#[cfg_attr(miri, ignore = "...")]`.
  - Pin `rustls >= 0.23.46` (patching `GHSA-w44r-93j7-qv28` ServerHello KX downgrade), restrict outbound TLS 1.3 `CryptoProvider.kx_groups` to `[X25519MLKEM768, SECP384R1]` (omitting standalone `X25519` and `SECP256R1`), and restrict cipher suites to TLS 1.3.
  - Default OIDC / JWS verifiers to `ES384` (`P-384` + `SHA-384`) and `ML-DSA-87`, rejecting `EdDSA`, `ES256`, `RS256`, `HS256`, and `alg: "none"` unless legacy verification is explicitly opted in.
  - For OTA, catalog, and enterprise envelope signing, support CNSA-aligned hybrid (`HybridP384MlDsa87`: `ECDSA P-384 + ML-DSA-87`) and post-2027 pure PQC (`PureMlDsa87`: `ML-DSA-87` only), keeping `HybridEd25519MlDsa87` strictly for backward-compatible verification.
- **TypeScript / JavaScript (WebCrypto & Edge):**
  - Prefer `ES384` (`ECDSA P-384` + `SHA-384`) and `RS384` (`RSASSA-PKCS1-v1_5` + `SHA-384`) over `RS256`; reject `P-256` / `ES256` JWKs by default.
  - Bind imported JWKs strictly to `jwk.alg` when specified (or infer `ES384` for `EC P-384` and allow `RS384`/`RS256` only on `RSA` keys) and verify exact `header.alg` compatibility to prevent algorithm confusion.
- **Go:**
  - Verify `ES384` (`P-384` + `SHA-384`) and `ES512` (`P-521` + `SHA-512`) JWS tokens (`EdDSA`/`ES256` legacy verification only or strict `>= P-384` mode).
  - Prioritize WebAuthn `pubKeyCredParams` COSE algorithms `ES384` (`-35`) and `ES512` (`-36`) ahead of `ES256` (`-7`) and `EdDSA` (`-8`).
- **Kotlin / Android & DNSSEC Telemetry:**
  - Classify DNSKEY / RRSIG algorithms per the Dec 30, 2026 baseline: treat `Alg 14` (`ECDSAP384SHA384`) and `Alg 16` (`ED448`) as P-384 interim / PQC-ready, while flagging `Alg 13` (`ECDSAP256SHA256`) and `Alg 15` (`ED25519`) as pre-2028 transition posture.
- **Shell & OpenSSH:**
  - Configure `KexAlgorithms` to prioritize `mlkem768x25519-sha256,sntrup761x25519-sha512,ecdh-sha2-nistp521,ecdh-sha2-nistp384`, probing `sshd -Q kex` on OpenSSH `< 9.9` hosts so `sshd -t` never fails on unsupported algorithm names (falling back to `sntrup761x25519-sha512@openssh.com,ecdh-sha2-nistp521,ecdh-sha2-nistp384`), and drop standalone `curve25519-sha256` and `ecdh-sha2-nistp256`.
  - Generate operator SSH keys with `ssh-keygen -t ecdsa -b 521` (`ecdsa-sha2-nistp521` / `ecdsa-sha2-nistp384`) instead of `ed25519`, while preserving `*-cert-v01@openssh.com` and `CASignatureAlgorithms` where certificate authorities require them.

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
- **Supply-chain, wire parsing, desktop UI & deep verification:**
  - Use `google/zerocopy` (`FromBytes`, `IntoBytes`, `KnownLayout`, `Immutable`) backed by `proptest` instead of raw pointer casts or `transmute` for binary/wire header parsing.
  - Standardize cross-platform local desktop GUIs on `#![forbid(unsafe_code)]` **`iced 0.14`** with `default-features = false` and `tiny-skia` CPU software rasterization (zero `wgpu`/GPU driver DLLs, zero WebView2/Chromium runtimes, zero raw Win32 `HWND` FFI).
  - `cargo deny --locked check` (`deny.toml`: advisories, bans, licenses, sources).
  - `cargo vet check --locked` (`supply-chain/`) on standalone security-critical workspaces.
  - Property testing (`proptest`), Miri (`MIRIFLAGS="-Zmiri-tree-borrows -Zmiri-disable-isolation"`), Kani bounded model checking (`v1.1` for `Cargo.lock` v4), `google/anneal` (`v0.2.0-alpha.19`) Lean 4 MIR proofs (`UnitTheorem` Profile v1 pure-scalar kernels), and scheduled `cargo-mutants` where configured.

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
