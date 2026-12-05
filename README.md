<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sver0411/Sver0411/output/github-stats-crt.png?v=20261205120116">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Sver0411/Sver0411/output/github-stats.png?v=20261205120116">
  <img width="100%" alt="Sver's pixel-art GitHub stats" src="https://raw.githubusercontent.com/Sver0411/Sver0411/output/github-stats.png?v=20261205120116">
</picture>

<div align="center"><sub>GitHub stats show public activity.</sub></div>

<div align="center">
  <br>
  <code>EDGE AI</code>&nbsp;&nbsp;·&nbsp;&nbsp;<code>IOT NETWORKING</code>&nbsp;&nbsp;·&nbsp;&nbsp;<code>RESILIENT CPS</code>
  <br><br>
  IoT Engineering undergraduate building reliable edge systems from sensing to on-device inference.
  <br><br>
  <a href="https://twclab.top">◈ ENTER WEBSITE</a>
  &nbsp;&nbsp;/&nbsp;&nbsp;
  <a href="https://github.com/Sver0411?tab=repositories">◇ OPEN INVENTORY</a>
  <br><br>
</div>

**★ FEATURED FLAGSHIPS (AIoT & CPS RESEARCH STACK)**

| Flagship | Layer & Highlight | Tech Stack |
| --- | --- | --- |
| [**SafeAge-ROS2**](https://github.com/Sver0411/SafeAge-ROS2) | **L4 Wireless CPS** · Keeps wireless multi-robot fleets from colliding or locking up at shared crossings, even when packets drop, clocks drift, or the gateway crashes — combining exit-aware reservations and self-braking leases in a lightweight zero-allocation C++17 core | `C++17` `Python` `ROS 2` |
| [**ShiftProof-CSI**](https://github.com/Sver0411/ShiftProof-CSI) | **L1 Wireless Sensing** · Camera-free indoor activity and fall sensing using ordinary ESP32-S3 Wi-Fi signals. Automatically cancels per-packet RF chip jitter, abstains when unsure instead of crying wolf, fits in tiny MCU memory, and includes a live two-board web demo | `C11` `Python` `ESP32-S3` |
| [**PQ-Slipstream**](https://github.com/Sver0411/PQ-Slipstream) | **L3 PQ Security** · Brings quantum-resistant encryption to tiny, lossy IoT links without draining battery. Recovers lost handshake pieces on the fly, cuts sleep-wake traffic dramatically with crash-safe leases, and runs allocation-free in `no_std` Rust + C11 | `Rust` `C11` `ML-KEM` |
| [**ASH-Offload**](https://github.com/Sver0411/ASH-Offload) | **L4 Edge Offloading** · Lets battery-powered edge cameras offload hard frames to a gateway GPU over flaky links without missing deadlines. Sends features progressively in stages, keeps a local fallback draft ready, and batches GPU work safely on ESP32-S3 | `C11` `C++17` `ESP32-S3` |
| [**IoT-MPQUIC-Scheduler**](https://github.com/Sver0411/IoT-MPQUIC-Scheduler) | **L3 Transport** · Delivers urgent IoT alarms on time over unreliable Wi-Fi, 5G, and satellite links by rescuing only lost pieces before deadlines — built directly inside real encrypted `XQUIC`/`BoringSSL` alongside live TCP traffic · [**Paper**](https://github.com/Sver0411/IoT-MPQUIC-Scheduler/blob/main/papers/dh-quic/manuscript.pdf) | `C` `Python` `MPQUIC` |
| [**sqrtw-aoi-csit-artifacts**](https://github.com/Sver0411/sqrtw-aoi-csit-artifacts) | **L3 Theory** · Proves how wireless base stations should schedule updates to keep sensor data fresh under worst-case fading or jamming — showing why square-root weighting and randomized water-filling beat naive greedy rules, backed by exact proof certificates and a fast C++17 kernel | `C++17` `Python` `AoI` |
| [**TAIS**](https://github.com/Sver0411/TAIS) | **L2 Hub** · Adapts how often low-power IoT sensors sample and transmit while catching drifting or faulty nodes in real time — using neighbor cross-checks and a lightweight ESP32-S3 C11 core validated on real LoRa logs and indoor sensor networks · [**Paper**](https://github.com/Sver0411/TAIS/blob/main/papers/tais-closed-loop/manuscript.pdf) | `C11` `Python` `ESP32-S3` |
| [**NetAdapt-IoT**](https://github.com/Sver0411/NetAdapt-IoT) | **L3 Freshness** · Balances fresh sensor readings, urgent alarm deadlines, and device fairness on low-power LoRa gateways without starving slow nodes — verified on real ESP32-S3 silicon, LoRa traces, and multi-mote traffic · [**Paper**](https://github.com/Sver0411/NetAdapt-IoT/blob/main/papers/netadapt-iot/manuscript.pdf) | `C11` `Python` `ESP32-S3` |
| [**AgriTinyVision**](https://github.com/Sver0411/AgriTinyVision) | **L4 Edge AI** · Keeps tiny crop-disease vision models accurate on ESP32-S3 orchard cameras when lighting or farms change, deciding smartly between adapting locally and deferring tricky photos to the cloud under tight upload budgets · [**Paper**](https://github.com/Sver0411/AgriTinyVision/blob/main/research/field-edge-audit/paper/manuscript_compag.pdf) | `PyTorch` `C99` `ESP-IDF` |
| [**EdgeFaultLab**](https://github.com/Sver0411/EdgeFaultLab) | **L4 Resilience** · Stress-tests distributed edge and IoT apps with repeatable, controlled failures — packet drops, delays, and sensor glitches — paired with automated recovery checks | `Python` `Testing` `Reliability` |

**◈ FOUR-LAYER AIoT RESEARCH STACK**

```mermaid
flowchart LR
    L1["L1 · Reliable Sensing<br/>SensorTrust (C11)<br/>ShiftProof-CSI"] --> L2["L2 · Adaptive Observation<br/>AdaptiveSense · TAIS"]
    L2 --> L3["L3 · Networking, Security & Scheduling<br/>PQ-Slipstream · IoT-MPQUIC-Scheduler<br/>EventGuard-LoRa · NetAdapt-IoT<br/>sqrtw-aoi-csit-artifacts"]
    L3 --> L4["L4 · Edge AI & CPS Validation<br/>SafeAge-ROS2 · ASH-Offload · AgriTinyVision<br/>TinyEdgeBench · EdgeFaultLab<br/>AgriTwin-CPS · Smart-Agriculture-Edge-AI"]
```

<div align="center"><sub>PLAYER SVER0411 · EDGE SYSTEMS BUILDER · PRESS START TO EXPLORE</sub></div>
