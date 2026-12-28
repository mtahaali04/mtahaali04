<p align="center">
  <a href="https://mtahaali04.github.io">
    <img src="./assets/hero-banner.svg" width="100%" alt="Muhammad Taha Ali — Systems Programming, Linux Security &amp; DSP" />
  </a>
</p>

<p align="center">
  <a href="https://mtahaali04.github.io">
    <img src="https://img.shields.io/badge/LIVE_PORTFOLIO_%E2%86%97-FF5A1F?style=flat-square&logoColor=111214" alt="Live Portfolio" />
  </a>
  &nbsp;
  <a href="mailto:mtahaali2007@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-mtahaali2007%40gmail.com-1A1B1E?style=flat-square&labelColor=2B2D31" alt="Email" />
  </a>
  &nbsp;
  <a href="https://github.com/mtahaali04">
    <img src="https://img.shields.io/badge/GITHUB-%40mtahaali04-1A1B1E?style=flat-square&labelColor=2B2D31&logo=github&logoColor=EDE8DF" alt="GitHub" />
  </a>
</p>

- **Linux Kernel Security & eBPF:** Tracing `openat`, `execve`, `tcp_v4_connect`, and `unlinkat` at ring-0 with `libbpf` CO-RE ring buffers, stateful kill-chain correlation, and automated `SIGSTOP` containment.
- **Network & DSP Threat Detection:** Converting packet-arrival streams into spectral telemetry using Power Cepstrum fundamental recovery, dual `60s` / `300s` FFT windows, and zero-phase Butterworth filtering.
- **Systems & Backend Engineering:** Building deterministic data structures, POSIX shared-memory utilities in C, stateful Flask/SocketIO services, and high-contrast telemetry interfaces.

---

## Flagship Work

### [AEGIS eBPF](https://github.com/mtahaali04/aegis-ebpf)

<p align="center">
  <a href="https://github.com/mtahaali04/aegis-ebpf">
    <img src="./assets/aegis-workflow.svg" width="100%" alt="AEGIS eBPF animated kernel containment pipeline" />
  </a>
</p>

- Tri-engine collector (`libbpf` CO-RE ring buffer, BCC fallback, and deterministic mock replay) tracking multi-process kill chains including `memfd_create`/`execveat` and `io_uring` evasion.
- Enforces Auto-Freeze containment (`SIGSTOP`/`SIGKILL`/`SIGCONT`, optional `lsm/file_open` blocking) alongside a live YAML rule studio and AI/heuristic forensic triage.

`Linux eBPF / BCC` `Python · Flask` `React · Vite` `Tailwind CSS`

### [Spectral NetGuard](https://github.com/mtahaali04/spectral-netguard)

<p align="center">
  <a href="https://github.com/mtahaali04/spectral-netguard">
    <img src="./assets/netguard-workflow.svg" width="100%" alt="Spectral NetGuard animated DSP and cepstrum signal chain" />
  </a>
</p>

- 5-tuple flow tracker with Welch PSD, Raw FFT, and Lomb-Scargle estimators paired with Power Cepstrum harmonic-comb recovery across `60s` micro and `300s` macro windows.
- Live zero-phase Butterworth SOS passband filter preview, synchronized STFT waterfall crosshairs, and native libpcap/PCAPNG replay scrubber.

`Python · Flask` `SocketIO` `ES6 JavaScript` `DSP / PCAP`

### [SOS Dispatch Engine](https://github.com/mtahaali04/sos-dispatch-engine)

<p align="center">
  <a href="https://github.com/mtahaali04/sos-dispatch-engine">
    <img src="./assets/sos-workflow.svg" width="100%" alt="SOS Dispatch Engine animated priority routing pipeline" />
  </a>
</p>

- Custom `O(log n)` `MaxHeap` incident priority queue with deterministic FIFO tie-breaking to prevent starvation among equal-severity emergencies.
- Shortest-path Dijkstra routing over local OpenStreetMap graph data with Haversine distance heuristics, angle-based polyline simplification, and SQLite fleet state tracking.

`Python` `Flask` `SQLite` `Data Structures`

---

## Labs & Engineering Notes

| Project | Domain | Summary |
| --- | --- | --- |
| **Autonomous Threat Hunting & SOAR Sandbox** | `Security` | Python security engine paired with a TypeScript/React analyst dashboard for structured incident triage. |
| **POSIX Shared-Memory Systems Tooling** | `Linux / C` | C-based IPC utilities using `shm_open`, `mmap`, and read-only memory guards on Linux. |
| **Embedded & Wireless Exploration** | `Hardware` | LoRa/Wio-E5 power profiling with Nordic PPK2 and ESP32 + MPU6050 interrupt-driven motion sentinel design. |
| **Automation Daemons** | `Automation` | Rate-limit-compliant Python monitoring bots with SQLite state tracking and Discord webhook alerting. |

## Technical Stack

| Domain | Tools & Technologies |
| --- | --- |
| **Systems & Security** | `C` `Linux (Ubuntu)` `eBPF / BCC` `POSIX IPC` `Networking / PCAP` |
| **Backend & Automation** | `Python` `Flask` `SocketIO` `SQLite` `Discord Webhooks` `Git / GitHub` |
| **Frontend & UI Craft** | `TypeScript` `React` `Vite` `Tailwind CSS` `Vanilla ES6` `OKLCH Design Systems` |
| **Engineering & Hardware** | `MATLAB / Simulink` `Cisco Packet Tracer` `Xilinx Vivado` `MARS MIPS` `ESP32 / I2C` |

<p align="center">
  <img src="./assets/footer-wave.svg" width="100%" alt="" />
</p>
