# Cross-Project & Cross-Organization Hardening Playbook

This playbook consolidates TitanHold's portable security, cryptographic, memory-safety, desktop UI, repository governance, and CI/CD hardening standards into a single self-contained blueprint. External projects and organizations may link, fork, or adapt any pillar independently alongside [`LANGUAGE_STANDARDS.md`](LANGUAGE_STANDARDS.md) and [`workflow-templates/`](../workflow-templates/).

---

## Pillar 1 — Post-Quantum & `>= P-384` Cryptographic Baseline

Aligned with the **Dec 30, 2026 USG Follow-Up Joint Statement on Post-Quantum Cryptography** (NSA Article 4687735, ODNI/ONCD/NSA/CISA/NIST) and **NIST Dec 2026 Cryptographic Algorithm Transitions**:

| Tier | Algorithms & Curves | Policy & Cutoff |
| :--- | :--- | :--- |
| **Prioritized Post-Quantum (PQC)** | **FIPS 203 `ML-KEM`** (TLS 1.3 `X25519MLKEM768` `0x11ec` / `SecP384r1MLKEM1024` `0x11ed`; OpenSSH `mlkem768x25519-sha256`), **FIPS 204 `ML-DSA`** (`ML-DSA-87` Category 5 / `ML-DSA-65`), **FIPS 205 `SLH-DSA`** | Required target for key establishment, release/OTA signing, and identity tokens; prefer hybrid PQC + `>= P-384` or pure `ML-DSA-87`. |
| **Interim Classical Bridges** | `ECDSA` / `ECDH` on **`P-384`** (`secp384r1`, `ES384`) and **`P-521`** (`secp521r1`, `ES512`); **`RSA-3072` / `RSA-4096`+** (firmware/OTA floor **`RSA-4096`**) | Permitted as interim bridges and hybrid companions **through Dec 31, 2028**. |
| **Deprecated Immediately** | `< 384`-bit curves: `ECDH P-256`, `ECDSA P-256` (`ES256`), `Ed25519` (`EdDSA`), standalone classical `X25519` (without `ML-KEM`) | **Disallowed for new use after Dec 31, 2027.** Keep legacy verification strictly opt-in for existing historical artifacts. |

### Portable Implementation Patterns

- **Pure-Rust TLS 1.3 & PQC without C/ASM toolchains:** Avoid wrappers that pull `aws-lc-sys` if you require `#![forbid(unsafe_code)]`, cross-platform MSVC builds without NASM/CMake, or Miri Tree Borrows compatibility. Combine `rustls >= 0.23.46` (`GHSA-w44r-93j7-qv28` fixed) with pure-Rust `fips203 >= 0.5.0`, `fips204 >= 0.5.1`, and `p384 >= 0.14.0`, restricting `CryptoProvider.kx_groups` to `[X25519MLKEM768, SECP384R1]` and TLS 1.3 cipher suites.
- **OIDC / JWS / WebAuthn strict algorithm binding:** Default verifiers to `ES384` (`P-384` + `SHA-384`), `ES512`, `RS384`, and `ML-DSA-87`; reject `ES256`/`EdDSA`/`HS256`/`alg: "none"` by default, bind `jwk.alg` strictly to `header.alg`, and place WebAuthn COSE `ES384` (`-35`) / `ES512` (`-36`) ahead of `ES256` (`-7`) / `EdDSA` (`-8`).
- **OpenSSH host compatibility (`sshd -t` safety):** Probe `sshd -Q kex` before emitting `mlkem768x25519-sha256` so OpenSSH `< 9.9` hosts (such as Ubuntu 24.04 `9.6p1`) fall back cleanly to `sntrup761x25519-sha512@openssh.com,ecdh-sha2-nistp521,ecdh-sha2-nistp384` while dropping standalone `curve25519-sha256` and `ecdh-sha2-nistp256`. Generate operator SSH keys with `ssh-keygen -t ecdsa -b 521`.

**Public Reference Implementations:**
- [`docs/LANGUAGE_STANDARDS.md`](LANGUAGE_STANDARDS.md#cryptographic-baseline-dec-30-2026-usgnist-pqc---p-384)
- [`TitanHold/Offutt`](https://github.com/TitanHold/Offutt) — Pure-Rust Omaha v3 server & air-gapped hybrid `P-384 + ML-DSA-87` / pure `ML-DSA-87` signing CLI
- [`TitanHold/TitaniumOS`](https://github.com/TitanHold/TitaniumOS) — Hardened OS update verifier & PQC OTA integration
- [`TitanHold/titanhold-dev`](https://github.com/TitanHold/titanhold-dev) — PQC OpenSSH provisioning & pure-Rust TLS/OIDC hardening

---

## Pillar 2 — High-Assurance Rust, Supply-Chain Auditing & Formal Verification

1. **`#![forbid(unsafe_code)]` & OS-Leaf Isolation:** Apply `#![forbid(unsafe_code)]` to all pure-logic, parser, CLI, MCP, exporter, and desktop GUI crates; isolate unavoidable OS/FFI calls into thin leaf crates with RAII `Drop` guards.
2. **Mandatory Workspace Lints (`Cargo.toml`):**
   ```toml
   [workspace.lints.rust]
   unsafe_op_in_unsafe_fn = "deny"
   unused_must_use = "deny"

   [workspace.lints.clippy]
   undocumented_unsafe_blocks = "deny"
   multiple_unsafe_ops_per_block = "deny"
   ptr_as_ptr = "deny"
   borrow_as_ptr = "deny"
   cast_possible_truncation = "warn"
   ```
3. **Zero-`unsafe` Binary Parsing (`google/zerocopy`) & Fuzzing (`proptest`):** Replace raw pointer casts and `transmute` on wire/file headers with `zerocopy` (`FromBytes`, `IntoBytes`, `KnownLayout`, `Immutable`) backed by bounded `proptest` suites over malformed, truncated, and misaligned inputs.
4. **Machine-Verifiable Supply Chain (`cargo-deny` + `cargo-vet`):** Enforce `cargo deny --locked check advisories bans licenses sources` and `cargo vet check --locked` importing trusted audit sets (`google`, `mozilla`, `bytecode-alliance`).
5. **Deep Verification Pipeline (`.github/workflows/verify.yml`):**
   - **Nextest:** `cargo nextest run --profile ci --workspace --locked` across Linux & Windows.
   - **Miri Tree Borrows:** `MIRIFLAGS="-Zmiri-tree-borrows -Zmiri-disable-isolation" cargo +nightly miri test --locked --lib -p <pure-crate>`.
   - **Kani Bounded Model Checking (`v1.1` for `Cargo.lock` v4):** Verify policy/fail-closed invariants via `const fn` / bounded-loop harnesses (`#[kani::unwind(N)]`).
   - **Formal Lean 4 MIR Proofs (`google/anneal` `v0.2.0-alpha.19`):** Extract pure-scalar `UnitTheorem` (`mirProfileVersion = 1`) kernels, split short-circuit `if a || b` branches into separate `if` / `else if` blocks to preserve `MirAbsSlot.join` liveness for `autoVerifyAcyclic`, avoid panicking `/` or `%` terminators where bit-shifts suffice, and verify with `0 sorry` axioms.
   - **Mutation Testing:** Scheduled `cargo-mutants` runs on core policy and parser crates.

**Public Reference Implementations:**
- [`TitanHold/guap-kit/docs/RUST_HARDENING_STANDARDS.md`](https://github.com/TitanHold/guap-kit/blob/main/docs/RUST_HARDENING_STANDARDS.md)
- [`TitanHold/guap-kit/deny.toml`](https://github.com/TitanHold/guap-kit/blob/main/deny.toml) & [`supply-chain/config.toml`](https://github.com/TitanHold/guap-kit/blob/main/supply-chain/config.toml)
- [`workflow-templates/rust-ci.yml`](../workflow-templates/rust-ci.yml)

---

## Pillar 3 — Safe Local Desktop UI Architecture (`iced 0.14` + `tiny-skia`)

For local administrative and forensic tools that render **untrusted strings from potentially compromised hosts** and must operate inside GPU-less environments (RDP, WinPE, Windows Sandbox, headless CI), configure **`iced 0.14`** with **`default-features = false`** and **`tiny-skia`** CPU software rasterization (excluding `wgpu`, `naga`, DirectX, Vulkan, and OpenGL at compile time):

| UI Option | Rendering Trust Boundary | Unmanaged C/C++ or GPU Drivers In-Process | Untrusted String Safety | License & Audit Fit | Assessment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`iced 0.14` (`tiny-skia` only)** | Pure-Rust CPU RGBA buffer (`softbuffer`) | **None** (OS windowing only) | **High** — out-of-band glyph rasterization | MIT / Apache-2.0; `0` RustSec vulns | **Recommended** |
| **`Slint` (`renderer-software`)** | Pure-Rust CPU software renderer | Minimal | **High** | GPLv3 / proprietary attribution / Commercial | Disqualified for permissive `Apache-2.0` stacks |
| **`egui` / `eframe`** | GPU mandatory (`wgpu` / `glow`) | **High** — vendor GPU drivers + `naga` | **Medium-High** (60 Hz redraw DoS risk) | MIT / Apache-2.0 | Weaker driver trust boundary |
| **`Xilem` / `Masonry` + `vello_cpu`** | Pure-Rust `vello_cpu` software renderer | Minimal | **High** | Apache-2.0 / MIT | Experimental (`v0.5.x`); revisit post-`1.0` |
| **`ratatui` + `crossterm` (TUI)** | In-band `stdout`/PTY byte stream | **None** | **Low by default** (`ANSI`/`CSI`/`OSC 52` injection) | MIT | Rescue/SSH mode only with strict byte stripping |
| **`GPUI` / `Blitz` / `Floem` / `Freya`** | GPU pipelines or C++ Skia FFI (`Freya`) | **High** | **Medium-High** | Mixed | Higher `unsafe`/FFI & pre-`1.0` churn |
| **WebView (`Tauri`, Electron)** | `WebView2` (Chromium/V8 JIT) / `WebKitGTK` | **Severe** (~35M+ LoC C++ browser) | **Low-Medium** (DOM XSS surface) | MIT / Apache-2.0 | Avoid for security-sensitive local tools |
| **Raw Win32 (`winsafe`) / GTK / Qt** | Native OS/C++ toolkit callbacks | **High** (`HWND`/C++ FFI) | **Medium** | Mixed | Avoid; migrate to pure-Rust `tiny-skia` |

### Six Defense-in-Depth UI Hardening Controls (`H1`–`H6`)

1. **`H1` — UI / Privileged Worker Separation:** Run desktop GUIs strictly unprivileged (`Medium`/`Low` integrity) and broker privileged reads/mutations over local stdio or named pipes to a headless policy-gated worker.
2. **`H2` — File-Dialog Isolation & Windows Process Mitigations:** Avoid in-process Windows COM `IFileSaveDialog` (`rfd`), which loads third-party Shell Extension DLLs and blocks **Code Integrity Guard (`CIG`)** and **Arbitrary Code Guard (`ACG`)**. Use an in-app path bar or unprivileged dialog broker subprocess, then enable `SetProcessMitigationPolicy` (`CIG`, `ACG`, `ExtensionPointDisable`, `StrictHandleCheck`, and CET Shadow Stacks).
3. **`H3` — Minimal UI Feature Flags:** Use `iced::clipboard::write` instead of `arboard` with default `image-data` (eliminating unused image decoders and duplicate clipboard crates), and drop `linux-theme-detection` (`mundy`/`zbus` D-Bus async stack) when deterministic dark/light toggles suffice.
4. **`H4` — Static Embedded Fonts:** Embed audited open-source UI and monospace fonts via `include_bytes!` and skip user-writable host font directories to avoid `memmap2` file-truncation hazards and untrusted host font parsing.
5. **`H5` — BiDi Spoofing Sanitization & Shaping Bounds:** Escape Unicode Bidirectional Override codepoints (`U+202A..U+202E`, `U+2066..U+2069`) and C0/C1 controls in table cells, cap displayed cell lengths, and bound user regexes with `RegexBuilder::size_limit`.
6. **`H6` — Forensic-Profile Lockdown:** Gate host clipboard writes and optionally suppress UIAutomation / AT-SPI tree export under forensic read-only profiles.

**Public Reference Implementations:**
- [`TitanHold/guap-kit/docs/WIN32_UI_REMOVAL_PLAN.md`](https://github.com/TitanHold/guap-kit/blob/main/docs/WIN32_UI_REMOVAL_PLAN.md)
- [`TitanHold/guap-kit/crates/guap-gui-iced`](https://github.com/TitanHold/guap-kit/tree/main/crates/guap-gui-iced)
- [`TitanHold/guap` Wiki — GUI Framework Decision & Comparison](https://github.com/TitanHold/guap/wiki/GUI-Framework-Decision-and-Comparison)

---

## Pillar 4 — 12-Language Static Analysis, Sanitizers & Pure-Static Web Hardening

All 12 technology families maintain deterministic linting, strict type checking, lockfile/digest pinning, and security scanners — see full per-language specifications in [`docs/LANGUAGE_STANDARDS.md`](LANGUAGE_STANDARDS.md):

- **Rust:** `cargo fmt`, `clippy -D warnings`, `cargo-deny`, `cargo-vet`, `nextest`, `proptest`, `Miri`, `Kani`, `google/anneal`.
- **Python:** `ruff check` + `ruff format --check` (`E/F/I/UP/B/SIM/RUF/S/PT/PERF`), `mypy --strict`, `uv.lock` (`--frozen`/`--offline`), `pip-audit`, `pytest` branch coverage, `hypothesis`, `python -I`/`-O`.
- **TypeScript & JavaScript:** `tsc --noEmit` (`strict`, `noUncheckedIndexedAccess`, `noImplicitOverride`, `verbatimModuleSyntax`), `--ignore-scripts`, `npm`/`bun audit`, Biome/Oxlint + `typescript-eslint` (`no-floating-promises`), `checkJs`, DOM-sink bans (`innerHTML`, `eval`, `new Function`).
- **Go:** `gofmt -l`, `go vet`, `golangci-lint`, `go test -race`, `govulncheck`, `gosec`, `testing.F` fuzzing, `CGO_ENABLED=0 -trimpath`, `text/template` `missingkey=error`.
- **Kotlin / Android:** `gradle/libs.versions.toml`, `gradle/verification-metadata.xml` SHA-256 checksums, R8 minification, Android Lint `warningsAsErrors`, Detekt, ktlint, CodeQL `java-kotlin` (using `--no-build-cache --rerun-tasks` to avoid cached-build extraction failures).
- **PowerShell & Shell:** `PSScriptAnalyzer` (`5.1`+`7.4`), PS 5.1 AST/BOM guard banning `&&`/`||`/`??`/`?:`, Pester v5, `shellcheck` (`-s sh` for POSIX/BusyBox), `shfmt -d`.
- **HCL, Docker, SQL & C/C++:** `tflint` + `trivy config`; `@sha256:` OCI digest-pinned multi-stage containers + non-root `USER` + `hadolint` + `trivy image` + Buildx SBOM/provenance; PostgreSQL (`plpgsql_check` + `squawk`) strictly separated from SQLite/D1 (`sqlfluff --dialect sqlite` + clean-room replay); C/C++ `-Wall -Wextra -Werror -Wshadow -Wformat=2 -fsanitize=address,undefined` + `clang-tidy` + `libFuzzer` (never reformatting upstream `*.patch` files).
- **Pure-Static Web & Edge:** Zero Workers/Functions on static Pages sites, externalized CSS/JS, self-only CSP without `'unsafe-inline'` (`style-src-attr 'none'`, `script-src-attr 'none'`, `frame-ancestors 'none'`, HSTS `preload`), `vnu`/HTMLHint + `Stylelint`, and edge WAF hardening via [`TitanHold/cloudflare-edge-hardening`](https://github.com/TitanHold/cloudflare-edge-hardening).

---

## Pillar 5 — Git SHA-256, Repository Governance & CI Workflow Security

1. **64-Character SHA-256 Git Repositories:** Initialize all code and companion `.wiki` repositories with `hash_algorithm: sha256` (`Git >= 2.41`), BOM-free UTF-8, and Unix LF (`\n`).
2. **Repository Protection Baseline:**
   - Default `main` branch protection with `required_linear_history = true`, squash-only merges, force-push/deletion disabled, and required CI + SAST status checks.
   - **Immutable Releases** enabled across all repositories so published release tags and checksummed assets cannot be silently overwritten.
   - GitHub **Private Vulnerability Reporting** enabled alongside a clear [`SECURITY.md`](../SECURITY.md).
3. **GitHub Actions Hardening (`zizmor`):**
   - Pin all external `uses:` actions to 40-character SHA-1 commit hashes (and org reusable workflows to 64-character SHA-256 hashes).
   - Use `actions/checkout@v7` with `persist-credentials: false`, workflow-level `permissions: contents: read`, explicit `timeout-minutes`, and `concurrency` cancellation.
   - Run `zizmorcore/zizmor-action` with `advanced-security: false`, `annotations: true`, and `online-audits: false` for uniform public and private repository enforcement.

**Public Reference Templates:**
- [`workflow-templates/rust-ci.yml`](../workflow-templates/rust-ci.yml)
- [`workflow-templates/python-ci.yml`](../workflow-templates/python-ci.yml)
- [`workflow-templates/static-site-ci.yml`](../workflow-templates/static-site-ci.yml)

---

## Pillar 6 — Sovereign & Self-Hosted Git/CI Portability

Writing workflows cleanly with standard SHA-pinned actions, self-contained scripts, and zero proprietary runner lock-in makes CI portable across sovereign or self-hosted environments:

- **Self-Hosted Open-Source Forge:** **Forgejo + Forgejo Actions (`forgejo-runner`)** runs ~90–95% of standard `.github/workflows/*.yml` syntax on ~150–300 MB RAM, supports Git-backed `.wiki` repos, linear-history branch protection, release freeze, Cargo/OCI registries, and 1-click push-mirroring to public GitHub repositories.
- **Open-Source Security Replacements:** Pair self-hosted **Renovate Bot** (dependency & 40-char Action SHA PR automation) with `cargo-deny` + `cargo-vet` + Clippy + `zizmor` + **Semgrep OSS / OpenGrep**.
- **Runner Isolation Invariant:** Scope self-hosted runners strictly to private repositories (or run single-use ephemeral VMs on an isolated DMZ VLAN); never attach persistent LAN runners to public repositories accepting external fork PRs.
