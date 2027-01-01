<p align="center">
  <a href="https://titanhold.ca"><img src="assets/mark.svg" width="88" height="88" alt="TitanHold"></a>
</p>

<h1 align="center">TitanHold</h1>

<p align="center">
  <strong>Security tooling you can read, run offline, and verify.</strong><br>
  Open-source, pure-Rust systems software for people who have to trust their tools.
</p>

<p align="center">
  <a href="https://titanhold.ca">titanhold.ca</a> &middot;
  <a href="https://github.com/TitanHold/.github/blob/main/SECURITY.md">Security policy</a> &middot;
  <a href="mailto:security@titanhold.ca">security@titanhold.ca</a> &middot;
  <a href="https://t.me/TitanHoldCA">Telegram (TitanHoldCA)</a> / Signal: <code>+1 (437) 332-1211</code>
</p>

| Memory-safe by default | Offline &amp; private | Verifiable end to end | Honest about status |
| --- | --- | --- | --- |
| Core tooling in Rust; untrusted-input parsers forbid `unsafe`. | Single-machine tools, no accounts, zero telemetry. | Verified boot, pinned-manifest builds, P-384 + ML-DSA-87 post-quantum signed releases, SHA-256 Git. | Every project states plainly whether it's production-ready. |

> [!WARNING]
> **All TitanHold projects are in Alpha.** Every repository in this organization is under active development and is not yet ready for production or public use. APIs, interfaces, and formats may change without notice. Beta builds are planned for **Q1 2027**.

---

## Open-Source Projects

### GUAP — Generalized Utility & Administration Platform
> [!WARNING]
> **Status: Alpha — Active Development, Not Ready for Public Use.**  
> GUAP suites are under active development and verification; interfaces, CLI flags, and packaging are subject to change prior to public release. Beta builds are planned for Q1 2027.

A pure-Rust, single-machine offline administration, diagnostics, and digital forensics ecosystem (`Apache-2.0`):

- **[`guap`](https://github.com/TitanHold/guap)** — Flagship offline AI & IT administration appliance federating the 10 GUAP domain suites with deterministic runbooks, policy-gated MCP routing, human approval cards, and a cross-platform Iced 0.14 (`tiny-skia` CPU software-rendered) desktop console.
- **[`guap-kit`](https://github.com/TitanHold/guap-kit)** — Shared 5-crate Rust foundation (`guap-table`, `guap-export`, `guap-mcp`, `guap-gui-iced`, `guap-volume`).
- **[`guap-e2e`](https://github.com/TitanHold/guap-e2e)** — Unified cross-workspace E2E verification harness, synthetic fixtures, and compliance scanner.
- **[`guap-code`](https://github.com/TitanHold/guap-code)** — Open-weight Rust-first code-analysis model training pipeline emitting GGUF models for the containable local GUAP stack.
- **Domain Suites (`*2rust`):**
  - [`robocopy2rust`](https://github.com/TitanHold/robocopy2rust) — Robocopy job orchestrator, live runner, and offline auditor.
  - [`mail2rust`](https://github.com/TitanHold/mail2rust) — Pure-Rust email and mailbox migration suite (`PST`/`MSG`/`OLM`/`MBOX`/`Maildir`/`EML`).
  - [`chrome2rust`](https://github.com/TitanHold/chrome2rust) — Multi-browser cache and profile forensic inspector and media carver.
  - [`android2rust`](https://github.com/TitanHold/android2rust) — ADB/Fastboot orchestrator and offline Android forensic inspector.
  - [`forensics2rust`](https://github.com/TitanHold/forensics2rust) — Read-only Windows DFIR suite (`EVTX`, offline Registry hives, `SRUM`, Prefetch/artifacts, crash dumps).
  - [`winctl2rust`](https://github.com/TitanHold/winctl2rust) — Non-hooking Windows command automation, CoreAudio, and DDC/CI display management.
  - [`net2rust`](https://github.com/TitanHold/net2rust) — Network socket/route inspection, NDIS ETW & PCAP analysis, and LAN diagnostics.
  - [`sys2rust`](https://github.com/TitanHold/sys2rust) — Process/handle/service inspection, hardware/WMI tools, and `#![forbid(unsafe_code)]` PE32/PE32+/.NET analyzer.
  - [`fs2rust`](https://github.com/TitanHold/fs2rust) — File search, multi-algorithm hashing, NTFS `$UsnJrnl`/SMART/ADS inspection, and structured data suite.
- **Python Companion (`MIT`):**
  - [`mail2mail`](https://github.com/TitanHold/mail2mail) — Universal offline mailbox converter and MCP server.

### Hardened OS & Release Infrastructure *(Alpha)*
- **[`TitaniumOS`](https://github.com/TitanHold/TitaniumOS)** ([titaniumos.org](https://titaniumos.org)) — Security-hardened, de-Googled ChromiumOS fork for `amd64-generic` (`Apache-2.0`, Alpha).
- **[`Offutt`](https://github.com/TitanHold/Offutt)** ([offutt.ca](https://offutt.ca)) — Zero-telemetry, pure-Rust Omaha v3 update server and air-gapped post-quantum cryptographic release signing CLI (`Apache-2.0`, Alpha).

### Edge Security, Status & Intake *(Alpha)*
- **[`agent-intake`](https://github.com/TitanHold/agent-intake)** ([intake.titanhold.ca](https://intake.titanhold.ca), [Discovery](https://titanhold.ca/.well-known/agent-intake.json)) — Zero-cost Cloudflare Worker and stateless Streamable HTTP MCP intake for machine-verifiable AI/agent bug, security, and improvement reports across public TitanHold repositories (`Apache-2.0`, Alpha · Live).
- **[`cloudflare-edge-hardening`](https://github.com/TitanHold/cloudflare-edge-hardening)** ([Wiki](https://github.com/TitanHold/cloudflare-edge-hardening/wiki)) — Zero-dependency Python toolkit hardening Cloudflare Free-plan zones and static Pages sites with a 5-rule WAF stack and ASN-deduplicated `<10k` IP threat list generator (`MIT`, Alpha).
- **[`file-corpus`](https://github.com/TitanHold/file-corpus)** ([Wiki](https://github.com/TitanHold/file-corpus/wiki)) — Clean-room synthetic test corpus and edge fixtures across 10 file domains for parser testing and validation (`MIT`, Alpha).

### Infrastructure Toolkits & Appliances *(Alpha)*
- **[`titanhold-dev`](https://github.com/TitanHold/titanhold-dev)** — Hardened multi-hypervisor Google Antigravity development appliance (Hyper-V Gen 2, KVM, macOS `vz`) managed over Cloudflare Zero Trust (`Apache-2.0`, Alpha).
- **[`cohere-tools`](https://github.com/TitanHold/cohere-tools)** — Trial-safe Cohere v2 MCP server and Antigravity plugin: local BM25 corpus indexing, Rerank, SHA-256 cached Embed v4 hybrid search, grounded Command A chat, and monthly call guards (`MIT`, Alpha).

### Public Websites *(`MIT`, Pure-Static Cloudflare Pages)*
- [`TitanHold.ca`](https://github.com/TitanHold/TitanHold.ca) ([titanhold.ca](https://titanhold.ca/)) &middot; [`guap.ca`](https://github.com/TitanHold/guap.ca) ([guap.ca](https://guap.ca/)) &middot; [`TitaniumOS.org`](https://github.com/TitanHold/TitaniumOS.org) ([titaniumos.org](https://titaniumos.org/)) &middot; [`Offutt.ca`](https://github.com/TitanHold/Offutt.ca) ([offutt.ca](https://offutt.ca/))

---

## Engineering & Security Hardening Standards

Our cross-project security, cryptographic, static-analysis, and CI/CD standards are published openly for reuse across projects and organizations:

- **[Cross-Project Hardening Playbook](https://github.com/TitanHold/.github/blob/main/docs/HARDENING_PLAYBOOK.md)** — PQC (`ML-KEM`/`ML-DSA`/`SLH-DSA` & `>= P-384`), formal Rust verification (`google/anneal`, `Kani`, `Miri`, `cargo-vet`), safe local desktop UIs (`iced 0.14` + `tiny-skia`), repository governance & release immutability, and self-hosted CI portability.
- **[12-Language & CI Standards Handbook](https://github.com/TitanHold/.github/blob/main/docs/LANGUAGE_STANDARDS.md)** — Per-language linting, typing, supply-chain, sanitizer, and `zizmor`-audited GitHub Actions rules.
- **[SHA-Pinned Workflow Templates](https://github.com/TitanHold/.github/tree/main/workflow-templates)** — Reusable `permissions: contents: read` Rust, Python, and static-site CI blueprints.
- **[GUAP Rust Hardening Standards](https://github.com/TitanHold/guap-kit/blob/main/docs/RUST_HARDENING_STANDARDS.md)** — `#![forbid(unsafe_code)]`, OS-leaf FFI isolation, `zerocopy`, and deep verification configuration.

---

## Git SHA-256 Repositories

All 29 public `TitanHold` repositories use Git's **SHA-256 object format** (`hash_algorithm: sha256`, 64-character object IDs). Ensure your local Git client is **Git 2.41 or newer** when cloning or contributing.
