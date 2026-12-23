<p align="center">
  <a href="https://titanhold.ca"><img src="assets/mark.svg" width="88" height="88" alt="TitanHold"></a>
</p>

<h1 align="center">TitanHold</h1>

<p align="center">
  <strong>Security tooling you can read, run offline, and verify.</strong><br>
  Canadian open-source, pure-Rust systems security organization (<a href="https://titanhold.ca">titanhold.ca</a>) for people who have to trust their tools.<br>
  <sub><em>Identity notice: TitanHold (Canada, <code>titanhold.ca</code> / <code>github.com/TitanHold</code>) is unaffiliated with the Wyoming commercial entity TITANHOLD LLC (<code>titanhold.app</code>).</em></sub>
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

### Edge Security, Status & Reference Tooling *(Alpha)*
- **[`file-corpus`](https://github.com/TitanHold/file-corpus)** ([Wiki](https://github.com/TitanHold/file-corpus/wiki)) — Clean-room synthetic test corpus and edge fixtures across 10 file domains for parser testing and validation (`MIT`, Alpha).
- **[`cloudflare-edge-hardening`](https://titanhold.ca/#projects)** — Cloudflare Free-plan security and performance hardening toolkit, 5-rule WAF stack, and ASN-deduplicated `<10k` IP threat list generator (`MIT`, Alpha; source repository currently private during Alpha review — see [titanhold.ca](https://titanhold.ca/)).
- **[`EyeEh`](https://eyeeh.ca/)** ([Breaches](https://eyeeh.ca/breaches/), [Atom Feed](https://data.eyeeh.ca/feed.xml)) — Public zero-sign-in Canadian business service status page monitoring 33 essential web services, 23 official vendor advisory feeds, and 10 breach/cyber advisory feeds on Cloudflare Pages & R2 (`MIT`, Alpha; source repository currently private during Alpha review).

---

## Git SHA-256 Repositories

All `TitanHold` repositories use Git's **SHA-256 object format** (`hash_algorithm: sha256`, 64-character object IDs). Ensure your local Git client is **Git 2.41 or newer** when cloning or contributing.
