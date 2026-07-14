# vpn-platform

Consumer VPN product shipped on **iOS, Android, macOS (Catalyst), tvOS and Windows**, with its own control plane, payment flow and node fleet. **Source is closed** (live commercial product); this repo is an engineering write-up.

## Scope

- **Client apps** on 5 platforms with a shared design language, App Store / Google Play review-hardened.
- **Tunnel engines**: xray-core and sing-box based, pure-TUN architecture (no local HTTP proxy hop).
- **Control plane**: FastAPI backend — subscriptions, per-device HWID slots, trials with abuse protection (device ID / IDFV / email / IP), payment webhooks, personal web cabinet.
- **Node fleet**: multi-country, REALITY / xhttp / Hysteria transports, per-node traffic quotas.

## Hard problems solved

### In-process tunnel on Android 12+
Android's SELinux forbids exec of downloaded binaries; spawning helper processes also breaks VpnService fd ownership. Solution: **tun2socks compiled into the app process via a custom gomobile AAR**, xray in-process, fd passed directly — no exec, no CLOEXEC races, works on Android 12+ where the process-based approach silently failed. Along the way: main-thread socket violations, log-level noise and fd flags each produced distinct "connected but no traffic" signatures — documented and fixed separately.

### One codebase → macOS and tvOS
Libbox/gomobile doesn't ship Catalyst/tvOS slices out of the box: rebuilt the Go mobile toolchain for **5 Apple platform slices**, added C stubs for Catalyst, App Group with Team-ID prefix quirks on macOS, and a QR-based login flow for tvOS (TV shows QR → phone app scans → server pairs the session) because typing keys with a remote is hostile.

### Memory-constrained Network Extension (iOS)
iOS kills NE processes above ~50 MB (jetsam). "VPN keeps reconnecting" turned out to be OOM: fixed by shrinking socket buffer sizes and trimming allocations — stable connections on all devices since.

### Protocol work
REALITY requires a plausible TLS fingerprint, compact target certificates (<2 KB) and exact transport settings — extra fields in xhttp settings cause silent 400s. Built 3-level config validation to catch this class of errors before rollout.

## Results

- 4 native apps in production through Apple/Google review (plus Windows client), single control plane.
- p50 added latency ~10 ms on nearby nodes; tunnel survives network transitions (Wi-Fi ↔ LTE).
- Node fleet operations (adding a node, moving a host, rotating certs) reduced to documented runbooks.

## Stack

Swift (+ NetworkExtension), Kotlin, Go (gomobile), C interop, Python/FastAPI, PostgreSQL, nginx, xray-core, sing-box.

