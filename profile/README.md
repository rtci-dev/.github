<p align="center">
  <img src="https://raw.githubusercontent.com/rtci-dev/.github/main/profile/rtci-logo.png" alt="RTCI" width="110" style="border-radius:22px" />
</p>

<h1 align="center">RTCI — High-Assurance Real-Time Infrastructure in Pure Rust</h1>

<p align="center">
  <a href="https://crates.io/crates/rtci"><img alt="crates.io" src="https://img.shields.io/crates/v/rtci?color=f2a65a&label=rtci" /></a>
  <a href="https://rtci.dev/docs/formal-verification"><img alt="Lean 4 Proofs" src="https://img.shields.io/badge/Lean%204-193%20theorems%20%C2%B7%200%20sorry-6cc4d9" /></a>
  <a href="https://rtci.dev/docs/security"><img alt="Fuzz Targets" src="https://img.shields.io/badge/fuzz%20targets-184%20(21%20crates)-4c8bf5" /></a>
  <a href="https://rtci.dev/docs/security"><img alt="ASan+LSan" src="https://img.shields.io/badge/ASan%2BLSan-30%2F30%20crates-2ea44f" /></a>
  <a href="https://rtci.dev/docs/benchmarks"><img alt="DataChannel" src="https://img.shields.io/badge/DataChannel-4.78%20Gbps%20(%231)-f2a65a" /></a>
  <a href="https://rtci.dev"><img alt="Docs" src="https://img.shields.io/badge/docs-rtci.dev-6cc4d9" /></a>
  <img alt="License" src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-lightgrey" />
</p>

<p align="center">
  <strong>Built by <a href="https://brainwires.net">Brainwires</a></strong> (<a href="https://github.com/Brainwires">github.com/Brainwires</a>) &middot;
  <a href="https://github.com/sponsors/Brainwires"><strong>Sponsor</strong></a> &middot;
  <a href="https://rtci.dev"><strong>rtci.dev</strong></a> &middot;
  <a href="https://rtci.dev/playground"><strong>Live Playground</strong></a> &middot;
  <a href="https://cloud.rtci.dev"><strong>cloud.rtci.dev</strong></a> &middot;
  <a href="https://reachmy.dev"><strong>reachmy.dev</strong></a> &middot;
  <a href="https://parol.social"><strong>parol.social</strong></a>
</p>

**RTCI** is a sans-I/O, memory-safe, pure-Rust WebRTC & real-time communications ecosystem engineered for **#1 measured throughput & tail latency**, **machine-checked formal verification**, and **post-quantum CNSA 2.0 / FIPS 140-3 readiness** — with zero ambient clocks, zero OpenSSL, and `24/31` `#![forbid(unsafe_code)]` library crates.

---

### Architecture & Ecosystem Flow

```mermaid
flowchart LR
  subgraph Apps["Production Apps & Browser Engines"]
    A1["rtci-access / reachmy.dev\n4:4:4 · 10-bit HDR10 · KVM"]
    A2["chromium-rtci\nSandboxed Chromium 162\nDTLS 1.3 + ML-KEM · 0.50ms RTT"]
    A3["rtci-live & rtci-chat\nWHIP/WHEP · E2EE Calls"]
    A4["Polyglot Apps\nPython · Swift · Bun · Deno · C99"]
  end

  subgraph Runtimes["Host Runtimes, Compliance & Multi-Language FFI"]
    R1["rtci-stream-driver\nTokio · smol · mio ShardPool"]
    R2["rtci-host v0.12\nSocket & Timer Host"]
    R3["rtci-ffi v0.7 & rtci-c\n5-Platform Prebuilt FFI + FIPS/CNSA"]
    R4["rtci-gov v0.2\nMulti-Tier DoD PKI · RFC 5280 · NIST 800-53 SIEM · CBOM"]
  end

  subgraph Core["rtci v1.7.1 — Pure Sans-I/O WebRTC Core (31 Crates)"]
    C1["Transport Core\nICE · STUN · TURN · DTLS 1.3 Pure ML-KEM-1024\nML-DSA-87 · FIPS 140-3 · SRTP · SFrame · SCTP"]
    C2["Edge Servers & Simulation\nrtci-sfu (Dynacast/SVC/Federation)\nrtci-turn (turns:5349 mTLS+CRL / SHA-256) · rtci-whip · rtci-simnet"]
    C3["Media, Broadcast & Fabric\nrtci-video (P010/I444) · rtci-audio (Opus/AEC3)\nrtci-record (LL-HLS) · rtci-ingest · rtci-moq · rtci-terminal"]
  end

  subgraph Kernel["Linux Kernel Fast Path"]
    K1["rtci-turn-ebpf (XDP / TC)\n4.82 Gbps @ 0% Userspace CPU\nIPv4 & IPv6 RFC 1624 Checksums"]
  end

  Apps --> Runtimes --> Core
  C2 --> Kernel
```

### Sans-I/O Loop & Defense-in-Depth Verification

```mermaid
flowchart TB
  subgraph Loop["Deterministic Sans-I/O Execution"]
    IN["Your Socket & Clock\nUDP/TCP/TLS · Instant"] -->|handle_read / handle_timeout| ENG["rtci State Machine\nICE → DTLS 1.3 PQ → SRTP / SCTP"]
    ENG -->|poll_write / poll_read / poll_event| OUT["Encrypted Datagrams\nFrames · FlightRecorder · getStats()"]
  end

  subgraph Verify["5-Layer Continuous Assurance (CI Gate)"]
    V1["1. Type Safety\n24/31 forbid(unsafe_code)\nData-carrying enum typestates"] --> V2["2. Lean 4 Formal Proofs\n17/17 modules · 193 theorems\n0 sorry · 0 custom axioms"]
    V2 --> V3["3. rtci-oracle Differential CI\n150,000+ randomized ops\n12 crates + live PC trace monitor"]
    V3 --> V4["4. Fuzzing & Sanitizers\n184 libFuzzer targets (21 crates)\n30/30 ASan+LSan · TSan · Miri · 17 Kani"]
    V4 --> V5["5. Interop, CVE & Key-Residue Gate\n9,235 tests · 52 CVE tests · 6 real browsers\nCycloneDX CBOM + VEX · SHA384SUMS · SLSA v1"]
  end
```

---

### Quickstart in 10 Seconds

```sh
# Add the core sans-I/O WebRTC engine to any Rust project
cargo add rtci@1.7.1

# Run the built-in NAT classifier, TURN/mobility probe, SDP inspector & PQ benchmark CLI
cargo install --git https://github.com/rtci-dev/rtci --tag v1.7.1 --example rtci-cli && rtci-cli doctor

# Or drop-in replace coturn in one container (native turns:5349 TLS 1.3 hot-reload, zero OpenSSL)
docker run -d --network host ghcr.io/rtci-dev/rtci-turn:latest --realm turn.example.com --use-auth-secret --static-auth-secret "$TURN_SECRET"
```

---

### Measured Highlights ([Full Reproducible Benchmarks →](https://rtci.dev/docs/benchmarks))

| Workload | `rtci` Result | Baseline Comparison |
| :--- | :--- | :--- |
| **DataChannel throughput (64 KiB / 10-ch)** | **4.78 Gbit/s** / **5.32 Gbit/s** | **#1 of 7 WebRTC stacks** (`str0m`, `webrtc-rs`, `rustrtc`, `Pion`, `libdatachannel`) |
| **Idle memory footprint (5,000 pairs)** | **27.1 KiB / peer** | Lowest RSS of all 7 stacks; **~38× lower per-PC RSS growth** inside Chromium |
| **Post-quantum handshake (`X25519MLKEM768`)** | **1.53 ms p50** (`0.50 ms` DC RTT in Chromium) | DTLS 1.3 + ML-KEM default; verified against Chromium & Firefox |
| **TURN relay (`rtci-turn` & `rtci-turn-ebpf`)** | **1,622 Mbit/s** userspace · **4.82 Gbit/s** XDP | **+37% faster** & **10.1× less RAM** than `coturn`; 0% userspace CPU in XDP |
| **Live SFU (`rtci-sfu` `ShardSfuHost`)** | **1.16 ms p99** · **33.5 MiB RSS** | Beats C++ `mediasoup` & Go `LiveKit` in same-host 3-way SFU benchmarks |
| **Formal & security assurance** | **193 Lean 4 theorems** · **184 fuzzers** · **9,235 tests** | **17/17** modules in `rtci-oracle` · **30/30** ASan+LSan · **52 CVE tests** · [Audit Packet `#114`](https://rtci.dev/docs/security) |

---

### Core Repositories

| Repository | Version | What It Is |
| :--- | :--- | :--- |
| [**`rtci`**](https://github.com/rtci-dev/rtci) | `v1.7.1` | 31-crate sans-I/O pure-Rust WebRTC & real-time stack (MIT / Apache-2.0) — ICE, continuous renomination, DTLS 1.2/1.3 + pure FIPS 203 `ML-KEM-1024` (`0x0202`) & `ML-DSA-87`, fail-closed FIPS 140-3 guard, SRTP/SFrame/Cryptex, SCTP, TURN/TURNS strict CNSA 2.0 mTLS + CRL + SHA-256-only + RFC 8016 mobility, IPv4/IPv6 eBPF XDP offload, SFU + multi-region federation, WHIP/WHEP, 10-bit HDR10 & 4:4:4 video, SIP/SDES/Voice AI, LL-HLS + PCI-DSS recording, SRT/RTMP/RTSP, `#![no_std]` MoQ, `FlightRecorder`, `rtci-terminal`, `rtci-cli`, CycloneDX 1.6 CBOM + VEX, `SHA384SUMS`, and **193 Lean 4 proofs**. |
| [**`rtci-gov`**](https://github.com/rtci-dev/rtci-gov) | `v0.2.0` | Federal, defense & regulated compliance pack (`AGPL-3.0-only OR Commercial` — $10k/company/yr micro-purchase tier): 1-call `FederalProfile` (CNSA 2.0 Pure PQC / Hybrid / FedRAMP High / SCIF Relay-Only / SHA-256 TURN client), multi-tier `DodPkiVerifier` (Root→Intermediate→Leaf, RFC 5280 constraints, CNSA 2.0 SPKI, CRL/OCSP, 1-call DTLS callback), restart-resumable NIST SP 800-53 SHA-384 SIEM `AuditTrail`, runtime CycloneDX 1.6 CBOM exporter, FIPS 140-3 CI, and CISA / SCIF ATO templates. |
| [**`rtci-access`**](https://github.com/rtci-dev/rtci-access) | `v0.14.1` | Self-hostable, end-to-end encrypted remote desktop, KVM-over-IP & remote terminal for **macOS, Linux & Windows** (4:4:4 Sharp Text, 10-bit HDR10, RFC 4588 RTX, 1-click virtual displays, scrubbed `FlightRecorder` diagnostics, signed 5-platform releases). Powers [reachmy.dev](https://reachmy.dev). |
| [**`chromium-rtci`**](https://github.com/rtci-dev/chromium-rtci) | `v162.0.8225.0-rtci.3` | Brave-style Chromium 162 patch overlay & signed macOS demo browser swapping C++ `libwebrtc` inside the real OS Seatbelt sandbox for pure-Rust `rtci` (DTLS 1.3 + `X25519MLKEM768`, 0.50 ms RTT). |
| [**`rtci-host`**](https://github.com/rtci-dev/rtci-host) | `v0.12.0` | Async Tokio host I/O runtime, socket drivers, and media integration layer for browser embedders and JS runtimes. |
| [**`rtci-ffi`**](https://github.com/rtci-dev/rtci-ffi) | `v0.7.0` | Prebuilt 5-platform FFI library (`linux-x64/arm64`, `macos-arm64/x64`, `windows-x64`) with Python (`asyncio`), Swift, Bun/Node.js, Deno, and C99 bindings. |
| [**`rtci-chrome-ext`**](https://github.com/rtci-dev/rtci-chrome-ext) | `v0.3.0` | Chrome MV3 extension + native WebSocket bridge bringing `rtci` WebRTC into stock Chrome with head-to-head benchmarks. |
| [**`rtci-site`**](https://github.com/rtci-dev/rtci-site) | Live | Source for [**rtci.dev**](https://rtci.dev) — interactive docs, `⌘K` search, live Cone/Symmetric NAT & TURN Playground, API explorer, and LLM-ready Markdown twins. |
| [**`rtci-live`**](https://github.com/rtci-dev/rtci-live) | Active | Ultra-low-latency WHIP/WHEP live broadcasting, WebM/fMP4 recording, moderated chat, and SFrame-authenticated P2P Swarm CDN. |
| [**`rtci-chat`**](https://github.com/rtci-dev/rtci-chat) | Active | Decentralized, censorship-resistant post-quantum end-to-end encrypted voice, video, and messaging ([parol.social](https://parol.social)). |
| [**`rtci-ring`**](https://github.com/rtci-dev/rtci-ring) | Published | Memory-zeroizing `ring` fork erasing RSA private key material before heap deallocation. |

---

### Engineering Deep Dives ([rtci.dev/blog](https://rtci.dev/blog) · [RSS](https://rtci.dev/blog/feed.xml))

- [**Replacing `coturn` in Pure Rust (+37% Faster) and Offloading TURN to Native Linux XDP at 4.82 Gbps**](https://rtci.dev/blog/ebpf-xdp-turn-replacing-coturn) — Head-to-head `coturn` benchmarks (`10.1×` less RAM), in-kernel `RATE_LIMITS` `max_bps` policing & `ROUTE_STATS` metering, a real least-privilege `CAP_BPF` Spectre v1 verifier catch, and live trans-Atlantic `99.93%` native XDP soak numbers.
- [**193 Lean 4 Theorems + a Differential Oracle on a Rust WebRTC Stack (and the 9 Bugs Our Audit & Fuzzer Actually Caught)**](https://rtci.dev/blog/lean4-oracle-and-9-bugs) — What belongs in Rust enums vs. Lean 4, wiring all 17/17 modules into `rtci-oracle`, and the 9 concrete bugs caught across our codebase.
- [**Swapping Out C++ `libwebrtc` Inside Sandboxed Chromium 162 for Pure-Rust `rtci`**](https://rtci.dev/blog/swapping-libwebrtc-in-chromium-162) — A 4-file Blink seam keeping Seatbelt sandboxing & Mojo `P2PSocketManager` intact (`2.26×` faster call setup, `1.94×` DataChannel throughput, dead-stripped `libwebrtc`).

---

### Managed Cloud & Free Public STUN

- **[RTCI Cloud (`cloud.rtci.dev`)](https://cloud.rtci.dev)** — Managed geo-routed TURN/TURNS (`5349`) + SFrame-E2EE WHIP/WHEP SFU with sovereign US/EU region pinning, native Linux XDP edge nodes, zero-interruption graceful drain, hard spend caps, and Bring-Your-Own-Cloud (BYOC) edge mode.
- **[ReachMyDevice (`reachmy.dev`)](https://reachmy.dev)** — Turnkey hosted remote desktop, KVM & terminal built on `rtci-access` (free direct P2P/STUN forever; Individual `$9/mo`, Team/MSP `$49/mo`, Platform/OEM `$299+/mo`).
- **Free public community STUN servers** (no account required, powered by `rtci-turn`):
  - `stun:turn-us.rtci.dev:3478` · `stun:turn-us.reachmy.dev:3478` (Kansas City, USA)
  - `stun:turn-eu.rtci.dev:3478` · `stun:turn-eu.reachmy.dev:3478` (Helsinki, Finland)

---

### Support Open-Source RTCI — Keep the Lights On

RTCI is built and maintained independently — no VC funding, no paywalled core, and free public US & EU STUN servers running 24/7 alongside continuous multi-browser interop, 184 fuzz targets, and Lean 4 formal verification.

If `rtci`, `rtci-access`, or our public STUN infrastructure saves you time or powers something you ship, **sponsoring even a small monthly amount directly helps keep the lights on** (servers, CI, signing certificates, and ongoing open-source maintenance):

- **[Sponsor on GitHub](https://github.com/sponsors/Brainwires)** — one-time or monthly sponsorships for individuals and teams.
- **Fund it through usage** — subscribe to [RTCI Cloud](https://cloud.rtci.dev) or [ReachMyDevice](https://reachmy.dev); commercial revenue goes straight back into open-source `rtci`.

### Commercial Support, Custom Integrations & Consulting

Need help replacing `libwebrtc`, deploying a CNSA 2.0 / FIPS 140-3 WebRTC pipeline, standing up a Bring-Your-Own-Cloud (BYOC) TURN/SFU edge, or embedding white-label browser KVM inside your product?

Work directly with the author (**[Joshua Guyette](https://joshguyette.com)** · **[Brainwires](https://brainwires.net)**):

- **Federal & Defense Commercial Licensing (`rtci-gov`)** — instant self-serve commercial waiver of `AGPL-3.0-only` + signed CISA Self-Attestation PDF (ACH or Card): [**Federal Contractor ($10,000/yr)**](https://buy.stripe.com/00w14obfI5X2dbVf4VcQU03) &middot; [**Defense Prime / Multi-Program OEM ($35,000/yr)**](https://buy.stripe.com/7sYbJ25Vo5X27RBe0RcQU02) (or direct ACH/Wire/PO via `josh@brainwires.net`).
- **Paid Integration & Architecture Sprints** — fixed-scope Rust / WebRTC / FFI / eBPF integration and performance tuning.
- **Commercial Support Retainers** — direct author access, priority fixes, and upgrade guidance for teams shipping `rtci` in production.
- **BYOC Edge & White-Label OEM KVM** — turnkey deployment of `rtci-edge` or ReachMyDevice inside your own VPC or customer portal.
- **Contact:** [josh@brainwires.net](mailto:josh@brainwires.net?subject=RTCI%20Commercial%20Support%20%2F%20Consulting)

---

<p align="center">
  <a href="https://github.com/sponsors/Brainwires"><strong>Sponsor on GitHub</strong></a> &middot;
  <a href="https://rtci.dev">rtci.dev</a> &middot;
  <a href="https://brainwires.net">brainwires.net</a> &middot;
  <a href="https://joshguyette.com">joshguyette.com</a> &middot;
  <a href="https://github.com/Brainwires">github.com/Brainwires</a> &middot;
  <a href="https://youtube.com/@BrainwiresCortex">YouTube @BrainwiresCortex</a> &middot;
  <a href="mailto:josh@brainwires.net">josh@brainwires.net</a>
</p>
