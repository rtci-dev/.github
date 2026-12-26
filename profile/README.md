<p align="center">
  <img src="https://raw.githubusercontent.com/rtci-dev/.github/main/profile/rtci-logo.png" alt="RTCI" width="110" style="border-radius:22px" />
</p>

<h1 align="center">RTCI — High-Assurance Real-Time Infrastructure in Pure Rust</h1>

<p align="center">
  <strong>Built by <a href="https://brainwires.net">Brainwires</a></strong> (<a href="https://github.com/Brainwires">github.com/Brainwires</a>) &middot;
  <a href="https://github.com/sponsors/Brainwires"><strong>Sponsor</strong></a> &middot;
  <a href="https://rtci.dev">rtci.dev</a> &middot;
  <a href="https://cloud.rtci.dev">cloud.rtci.dev</a> &middot;
  <a href="https://reachmy.dev">reachmy.dev</a> &middot;
  <a href="https://parol.social">parol.social</a>
</p>

RTCI is a sans-I/O, memory-safe, pure-Rust WebRTC & real-time communications ecosystem engineered for **ultra-low latency**, **formal verification**, and **post-quantum compliance**.

### Core Repositories

| Repository | What It Is |
| :--- | :--- |
| [**`rtci`**](https://github.com/rtci-dev/rtci) | 31-crate sans-I/O pure-Rust WebRTC stack (`1.3`, MIT / Apache-2.0) — ICE, DTLS 1.2/1.3, SRTP/SFrame, SCTP, TURN, native `turns:` TLS, Linux eBPF XDP TURN offload, SFU, WHIP/WHEP, mDNS, CNSA 2.0 (`ML-KEM-1024` + `ML-DSA-87`), optional FIPS 140-3 (`aws-lc-fips`), and 141 Lean 4 formal proofs. |
| [**`rtci-access`**](https://github.com/rtci-dev/rtci-access) | Self-hostable, end-to-end encrypted remote desktop, KVM-over-IP & remote terminal for **macOS, Linux & Windows** (WebRTC, zero-install browser viewer, hardware H.264, `rmdd` daemon). Powers [reachmy.dev](https://reachmy.dev). |
| [**`rtci-live`**](https://github.com/rtci-dev/rtci-live) | Ultra-low-latency WHIP/WHEP live broadcasting, WebM/fMP4 recording, server-authoritative moderated chat, and SFrame-authenticated P2P Swarm CDN (`rtci-swarm`). |
| [**`rtci-chat`**](https://github.com/rtci-dev/rtci-chat) | Decentralized, censorship-resistant post-quantum end-to-end encrypted voice, video, and messaging ([parol.social](https://parol.social)). |
| [**`rtci-host`**](https://github.com/rtci-dev/rtci-host) | Async host I/O runtime, socket drivers, and media integration layer for `rtci`. |
| [**`rtci-ffi`**](https://github.com/rtci-dev/rtci-ffi) | C11 / C++17 / JS FFI bindings to embed `rtci` without shipping 200 MB of `libwebrtc`. |
| [**`rtci-ring`**](https://github.com/rtci-dev/rtci-ring) | Memory-zeroizing `ring` fork erasing RSA private values before memory is freed. |
| [**`rtci-chrome-ext`**](https://github.com/rtci-dev/rtci-chrome-ext) · [**`chromium-rtci`**](https://github.com/rtci-dev/chromium-rtci) | *(Experimental)* Chrome MV3 extension and Chromium patch-overlay swapping `libwebrtc` for native `rtci` with head-to-head benchmarks. |

### Managed Cloud & Free Public STUN

- **[RTCI Cloud](https://cloud.rtci.dev)** — Managed geo-routed TURN/TURNS (`5349`) + SFrame-E2EE WHIP/WHEP SFU with sovereign US/EU region pinning, zero-ghost-billing hard caps, and Bring-Your-Own-Cloud (BYOC) edge mode.
- **[ReachMyDevice](https://reachmy.dev)** — Turnkey hosted remote desktop, KVM & terminal built on `rtci-access` (free direct P2P/STUN forever; Individual `$9/mo`, Team/MSP `$49/mo`, Platform/OEM `$299+/mo`).
- **Free public STUN servers** (no account required):
  - `stun:turn-us.rtci.dev:3478` (Kansas City, USA)
  - `stun:turn-eu.rtci.dev:3478` (Helsinki, Finland)

### Support Open-Source RTCI — Keep the Lights On

RTCI is built and maintained independently — no VC funding, no paywalled core, and free public US & EU STUN servers running 24/7 alongside continuous multi-browser interop, fuzzing, and Lean 4 verification.

If `rtci`, `rtci-access`, or our public STUN infrastructure saves you time or powers something you ship, **sponsoring even a small monthly amount directly helps keep the lights on** (servers, CI, signing certificates, and ongoing open-source maintenance):

- **[Sponsor on GitHub](https://github.com/sponsors/Brainwires)** — one-time or monthly sponsorships for individuals and teams.
- **Fund it through usage** — subscribe to [RTCI Cloud](https://cloud.rtci.dev) or [ReachMyDevice](https://reachmy.dev); commercial revenue goes straight back into open-source `rtci`.

### Commercial Support, Custom Integrations & Consulting

Need help replacing `libwebrtc`, deploying a CNSA 2.0 / FIPS 140-3 WebRTC pipeline, standing up a Bring-Your-Own-Cloud (BYOC) TURN/SFU edge, or embedding white-label browser KVM inside your product?

Work directly with the author (**[Joshua Guyette](https://joshguyette.com)** · **[Brainwires](https://brainwires.net)**):

- **Paid Integration & Architecture Sprints** — fixed-scope Rust / WebRTC / FFI / eBPF integration and performance tuning.
- **Commercial Support Retainers** — direct author access, priority fixes, and upgrade guidance for teams shipping `rtci` in production.
- **BYOC Edge & White-Label OEM KVM** — turnkey deployment of `rtci-edge` or ReachMyDevice inside your own VPC or customer portal.
- **Contact:** [josh@brainwires.net](mailto:josh@brainwires.net?subject=RTCI%20Commercial%20Support%20%2F%20Consulting)

---

<p align="center">
  <a href="https://github.com/sponsors/Brainwires"><strong>Sponsor on GitHub</strong></a> &middot;
  <a href="https://brainwires.net">brainwires.net</a> &middot;
  <a href="https://joshguyette.com">joshguyette.com</a> &middot;
  <a href="https://github.com/Brainwires">github.com/Brainwires</a> &middot;
  <a href="https://youtube.com/@BrainwiresCortex">YouTube @BrainwiresCortex</a> &middot;
  <a href="mailto:josh@brainwires.net">josh@brainwires.net</a>
</p>
