<p align="center">
  <img src="https://raw.githubusercontent.com/rtci-dev/.github/main/profile/rtci-logo.png" alt="RTCI" width="110" style="border-radius:22px" />
</p>

<h1 align="center">RTCI — High-Assurance Real-Time Infrastructure in Pure Rust</h1>

<p align="center">
  <strong>Built by <a href="https://github.com/Brainwires">Brainwires</a></strong> &middot;
  <a href="https://rtci.dev">rtci.dev</a> &middot;
  <a href="https://cloud.rtci.dev">cloud.rtci.dev</a> &middot;
  <a href="https://reachmy.dev">reachmy.dev</a>
</p>

RTCI is a sans-I/O, memory-safe, pure-Rust WebRTC & real-time communications ecosystem engineered for **ultra-low latency**, **formal verification**, and **post-quantum compliance**.

### Core Repositories

| Repository | What It Is |
| :--- | :--- |
| [**`rtci`**](https://github.com/rtci-dev/rtci) | 31-crate sans-I/O Rust WebRTC stack — ICE, DTLS 1.3, SRTP, SCTP, TURN, native `turns:` TLS, Linux eBPF XDP TURN offload, SFU, WHIP/WHEP, mDNS, CNSA 2.0 (`ML-KEM-1024` + `ML-DSA-87`), FIPS 140-3, and 125 Lean 4 formal proofs. |
| [**`rtci-access`**](https://github.com/rtci-dev/rtci-access) | Self-hostable, end-to-end encrypted remote desktop & remote terminal (WebRTC, zero-install browser viewer, hardware H.264, `rmdd` daemon). Powers [reachmy.dev](https://reachmy.dev). |
| [**`rtci-live`**](https://github.com/rtci-dev/rtci-live) | Ultra-low-latency WHIP/WHEP + P2P Swarm live broadcast platform. |
| [**`rtci-chat`**](https://github.com/rtci-dev/rtci-chat) | Post-quantum end-to-end encrypted voice, video, and messaging. |
| [**`rtci-host`**](https://github.com/rtci-dev/rtci-host) | Async host I/O runtime and platform drivers for `rtci`. |
| [**`rtci-ffi`**](https://github.com/rtci-dev/rtci-ffi) | C / C++ / JS FFI bindings to embed `rtci` without shipping 200 MB of `libwebrtc`. |

### Managed Cloud & Free Public STUN

- **[rtci Cloud](https://cloud.rtci.dev)** — Managed geo-routed TURN/TURNS (`5349`) + SFrame-E2EE WHIP/WHEP SFU with sovereign US/EU region pinning, zero-ghost-billing hard caps, and Bring-Your-Own-Cloud (BYOC) edge mode.
- **[ReachMyDevice](https://reachmy.dev)** — Turnkey hosted remote desktop & terminal built on `rtci-access` (free direct P2P/STUN forever, optional US & EU TURN/TLS relays).
- **Free public STUN servers** (no account required):
  - `stun:turn-us.rtci.dev:3478` (Kansas City, USA)
  - `stun:turn-eu.rtci.dev:3478` (Helsinki, Finland)
