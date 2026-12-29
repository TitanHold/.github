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
| Core tooling in Rust; untrusted-input parsers forbid `unsafe`. | Single-machine tools, no accounts, zero telemetry. | Verified boot, pinned-manifest builds, Ed25519 + ML-DSA-87 signed releases, SHA-256 Git. | Every project states plainly whether it's production-ready. |

> [!WARNING]
> **All TitanHold projects are in Alpha.** Every repository in this organization is under active development and is not yet ready for production or public use. APIs, interfaces, and formats may change without notice. Beta builds are planned for **Q1 2027**.

---

## Open-Source Projects

### GUAP — Generalized Utility & Administration Platform
> [!WARNING]
> **Status: Alpha — Active Development, Not Ready for Public Use.**  
> GUAP suites are under active development and verification; interfaces, CLI flags, and packaging are subject to change prior to public release. Beta builds are planned for Q1 2027.

A pure-Rust, single-machine offline administration, diagnostics, and digital forensics ecosystem (`Apache-2.0`):

- **[`guap`](https://github.com/TitanHold/guap)** — Flagship offline AI & IT administration appliance federating the 10 GUAP domain suites with deterministic runbooks, policy-gated MCP routing, human approval cards, and dual Win32/Iced consoles.
- **[`guap-kit`](https://github.com/TitanHold/guap-kit)** — Shared 6-crate Rust foundation (`guap-table`, `guap-export`, `guap-mcp`, `guap-gui-win32`, `guap-gui-iced`, `guap-volume`).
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
- **[`EyeEh`](https://github.com/TitanHold/EyeEh)** ([eyeeh.ca](https://eyeeh.ca/), [Wiki](https://github.com/TitanHold/EyeEh/wiki), [Breaches](https://eyeeh.ca/breaches/), [Network](https://eyeeh.ca/network/), [Knowledge](https://eyeeh.ca/knowledge/), [Atom Feed](https://data.eyeeh.ca/feed.xml)) — Public zero-sign-in Canadian business service status platform monitoring 33 essential web services, 10 Canadian sector editions, 40 Canadian ISP ASNs, 7 regulated-industry playbooks, 23 vendor advisory feeds, and 10 breach/cyber feeds on pure-static Cloudflare Pages & R2 (`Apache-2.0`, Alpha · Live).
- **[`EyeEh-Android`](https://github.com/TitanHold/EyeEh-Android)** ([eyeeh.ca](https://eyeeh.ca/)) — Independent Android companion app for EyeEh (`ca.eyeeh.app`): Canadian business service status, ISP BGP/`.ca` DNSSEC telemetry, advisories, and native on-device diagnostic probes (`Apache-2.0`, Alpha).
- **[`EyeEh-deep`](https://github.com/TitanHold/EyeEh-deep)** ([deep.eyeeh.ca](https://deep.eyeeh.ca/)) — Open, multi-dimensional public repository for Canadian open content (`Apache-2.0`, Alpha · Live).
- **[`EyeEh-GovData`](https://github.com/TitanHold/EyeEh-GovData)** ([govdata.eyeeh.ca](https://govdata.eyeeh.ca/)) — Open Canadian government data explorer and SHA-256-verified mirror (`Apache-2.0`, Alpha · Live).
- **[`agent-intake`](https://github.com/TitanHold/agent-intake)** ([intake.titanhold.ca](https://intake.titanhold.ca), [Discovery](https://titanhold.ca/.well-known/agent-intake.json)) — Zero-cost Cloudflare Worker and stateless Streamable HTTP MCP intake for machine-verifiable AI/agent bug, security, and improvement reports across public TitanHold repositories (`Apache-2.0`, Alpha · Live).
- **[`cloudflare-edge-hardening`](https://github.com/TitanHold/cloudflare-edge-hardening)** ([Wiki](https://github.com/TitanHold/cloudflare-edge-hardening/wiki)) — Zero-dependency Python toolkit hardening Cloudflare Free-plan zones and static Pages sites with a 5-rule WAF stack and ASN-deduplicated `<10k` IP threat list generator (`MIT`, Alpha).
- **[`file-corpus`](https://github.com/TitanHold/file-corpus)** ([Wiki](https://github.com/TitanHold/file-corpus/wiki)) — Clean-room synthetic test corpus and edge fixtures across 10 file domains for parser testing and validation (`MIT`, Alpha).

### Infrastructure Toolkits & Appliances *(Alpha)*
- **[`titanhold-dev`](https://github.com/TitanHold/titanhold-dev)** — Hardened multi-hypervisor Google Antigravity development appliance (Hyper-V Gen 2, KVM, macOS `vz`) managed over Cloudflare Zero Trust (`Apache-2.0`, Alpha).
- **[`titanhold-synology`](https://github.com/TitanHold/titanhold-synology)** — Zero-dependency Synology NAS (DSM 7.x) Python WebAPI toolkit, 2-tool MCP server, BusyBox `ash` scripts, blueprints, and Antigravity plugin (`MIT`, Alpha).
- **[`titanhold-unifi`](https://github.com/TitanHold/titanhold-unifi)** — Ubiquiti UniFi Site Manager API, Cloud Connector, local Integration APIs, SSH/CLI diagnostics, knowledge base, and Antigravity plugin (`MIT`, Alpha).
- **[`titanhold-level`](https://github.com/TitanHold/titanhold-level)** — Level.io RMM PowerShell 5.1/7+ scripts, REST API v2 module, declarative blueprints, knowledge base, and Antigravity plugin (`MIT`, Alpha).
- **[`cohere-tools`](https://github.com/TitanHold/cohere-tools)** — Trial-safe Cohere v2 MCP server and Antigravity plugin: local BM25 corpus indexing, Rerank, SHA-256 cached Embed v4 hybrid search, grounded Command A chat, and monthly call guards (`MIT`, Alpha).

### Public Websites *(`MIT`, Pure-Static Cloudflare Pages)*
- [`TitanHold.ca`](https://github.com/TitanHold/TitanHold.ca) ([titanhold.ca](https://titanhold.ca/)) &middot; [`guap.ca`](https://github.com/TitanHold/guap.ca) ([guap.ca](https://guap.ca/)) &middot; [`TitaniumOS.org`](https://github.com/TitanHold/TitaniumOS.org) ([titaniumos.org](https://titaniumos.org/)) &middot; [`Offutt.ca`](https://github.com/TitanHold/Offutt.ca) ([offutt.ca](https://offutt.ca/))

---

## Git SHA-256 Repositories

All 33 public `TitanHold` repositories use Git's **SHA-256 object format** (`hash_algorithm: sha256`, 64-character object IDs). Ensure your local Git client is **Git 2.41 or newer** when cloning or contributing.
