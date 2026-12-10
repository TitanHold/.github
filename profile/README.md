# TitanHold

Open-source systems security, pure-Rust administration and forensics tooling, hardened OS infrastructure, and edge security — maintained at **[titanhold.ca](https://titanhold.ca)**.

---

## Open-Source Projects

### GUAP — Generalized Utility & Administration Platform
> **Status: Active Development — Not Ready for Public Use.**  
> GUAP suites are under active development and verification; interfaces, CLI flags, and packaging are subject to change prior to public release.

A pure-Rust, single-machine offline administration, diagnostics, and digital forensics ecosystem (`Apache-2.0`):

- **[`guap`](https://github.com/TitanHold/guap)** — Flagship offline AI & IT administration appliance federating the 10 GUAP domain suites with deterministic runbooks, policy-gated MCP routing, human approval cards, and dual Win32/Iced consoles.
- **[`guap-kit`](https://github.com/TitanHold/guap-kit)** — Shared Rust foundation crates (`guap-table`, `guap-export`, `guap-mcp`, `guap-gui-win32`, `guap-gui-iced`).
- **[`guap-e2e`](https://github.com/TitanHold/guap-e2e)** — Unified cross-workspace E2E verification harness, synthetic fixtures, and compliance scanner.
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

### Hardened OS & Release Infrastructure
- **[`TitaniumOS`](https://github.com/TitanHold/TitaniumOS)** — Security-hardened, de-Googled ChromiumOS fork for `amd64-generic` (`MIT`).
- **[`Offutt`](https://github.com/TitanHold/Offutt)** — Zero-telemetry, pure-Rust Omaha v3 update server and air-gapped cryptographic release signing CLI (`MIT`).

### Edge Security & Reference Tooling
- **[`cloudflare-edge-hardening`](https://github.com/TitanHold/cloudflare-edge-hardening)** — Cloudflare Free-plan security and performance hardening toolkit, 5-rule WAF stack, and ASN-deduplicated `<10k` IP threat list generator (`MIT`).
- **[`file-corpus`](https://github.com/TitanHold/file-corpus)** — Example files and formats across diverse file types for parser testing and validation (`MIT`).

---

## Git SHA-256 Repositories

All `TitanHold` repositories use Git's **SHA-256 object format** (`hash_algorithm: sha256`, 64-character object IDs). Ensure your local Git client is **Git 2.41 or newer** when cloning or contributing.
