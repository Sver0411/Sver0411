<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sver0411/Sver0411/output/github-stats-crt.png?v=20261203092311">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Sver0411/Sver0411/output/github-stats.png?v=20261203092311">
  <img width="100%" alt="Sver's pixel-art GitHub stats" src="https://raw.githubusercontent.com/Sver0411/Sver0411/output/github-stats.png?v=20261203092311">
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
| [**SafeAge-ROS2**](https://github.com/Sver0411/SafeAge-ROS2) | **L4 Wireless CPS** · Keeps wireless multi-robot fleets collision- and deadlock-free even under packet loss, clock skew (`±30 s`), or gateway crashes. Combines crossing-exit reservations (`237/240` safe fleets, `0` deadlocks) with a zero-allocation C++17 kernel (`96 µs` P99 at 64 robots) and live `SIGKILL` fail-stop braking | `C++17` `Python` `ROS 2` |
| [**ShiftProof-CSI**](https://github.com/Sver0411/ShiftProof-CSI) | **L1 Wireless Sensing** · Camera-free indoor activity & fall sensing using ordinary 20 MHz Wi-Fi on ESP32-S3. Cancels per-packet RF gain/phase jitter to `9.1e-15`, proves single-link multipath limits, runs in `7,696 B` RAM (`0 B` heap) with bit-exact C11, and ships with a live two-board web demo & room calibrator | `C11` `Python` `ESP32-S3` |
| [**PQ-Slipstream**](https://github.com/Sver0411/PQ-Slipstream) | **L3 PQ Security** · Fits post-quantum handshakes (`X25519 + ML-KEM-512`) onto tiny, lossy 64 B IoT datagrams without draining battery. Recovers lost pieces (`127/128` vs. `56/128`), cuts sleep-wake traffic by `95.3%`, and runs in `3,632 B` stack / `0 B` heap `no_std` Rust + C11 (`33/33` audit checks) | `Rust` `C11` `ML-KEM` |
| [**ASH-Offload**](https://github.com/Sver0411/ASH-Offload) | **L4 Edge Offloading** · Lets battery-powered edge cameras offload hard frames over fading links without missing deadlines. Combines 2→4→8-bit feature slicing, deadline draft escrow (`81.32%` vs. `69.76%` local `< 300 ms`), and safe GPU batching in a `616 B` ESP32-S3 C11 controller (`18/18` audit checks) | `C11` `C++17` `ESP32-S3` |
| [**IoT-MPQUIC-Scheduler**](https://github.com/Sver0411/IoT-MPQUIC-Scheduler) | **L3 Transport** · Delivers urgent IoT alarms on time over unreliable Wi-Fi + 5G + LEO links by selectively rescuing only lost fragments before deadlines. Built inside real encrypted `XQUIC`/`BoringSSL` and audited across `1,024` connections (`99.7%` timeliness alongside live TCP CUBIC) · [**Paper**](https://github.com/Sver0411/IoT-MPQUIC-Scheduler/blob/main/papers/dh-quic/manuscript.pdf) | `C` `Python` `MPQUIC` |
| [**sqrtw-aoi-csit-artifacts**](https://github.com/Sver0411/sqrtw-aoi-csit-artifacts) | **L3 Theory** · Proves how wireless base stations should schedule updates to keep sensor data fresh under worst-case fading or jamming. Establishes exact minimax ratios (`3+2√2` deterministic, `2+√3` randomized water-filling) with exact rational proof certificates and a `1.33 µs/slot` C++17 kernel (`N=1024`) | `C++17` `Python` `AoI` |
| [**TAIS**](https://github.com/Sver0411/TAIS) | **L2 Hub** · Adapts how often IoT nodes sample and transmit while catching drifting or faulty sensors in real time. Runs in a zero-allocation C11 kernel (`3.25 KB` RAM on ESP32-S3), validated on `24` real LoRa hardware traces and the `54`-mote Intel Berkeley dataset · [**Paper**](https://github.com/Sver0411/TAIS/blob/main/papers/tais-closed-loop/manuscript.pdf) | `C11` `Python` `ESP32-S3` |
| [**NetAdapt-IoT**](https://github.com/Sver0411/NetAdapt-IoT) | **L3 Freshness** · Balances data freshness, hard deadlines, and device fairness on low-power LoRa gateways without starving slow nodes. Ships as a `4.52 KB` RAM ESP32-S3 C11 scheduler (`0.20–2.91 ms`) tested on real E220 LoRa traces and `54`-mote traffic · [**Paper**](https://github.com/Sver0411/NetAdapt-IoT/blob/main/papers/netadapt-iot/manuscript.pdf) | `C11` `Python` `ESP32-S3` |
| [**AgriTinyVision**](https://github.com/Sver0411/AgriTinyVision) | **L4 Edge AI** · Keeps tiny crop-vision models accurate in the field when lighting or farms change, under strict MCU memory budgets. Runs `INT8` MobileNetV2 (`527.84 ms`) with a `134 µs` / `1,836 B` RAM C99 adaptation layer on ESP32-S3 · [**Paper**](https://github.com/Sver0411/AgriTinyVision/blob/main/research/field-edge-audit/paper/manuscript_compag.pdf) | `PyTorch` `C99` `ESP-IDF` |
| [**EdgeFaultLab**](https://github.com/Sver0411/EdgeFaultLab) | **L4 Resilience** · Stress-tests distributed edge/IoT apps with repeatable, controlled failures (packet drops, delays, sensor glitches) and automated recovery checks | `Python` `Testing` `Reliability` |

**◈ FOUR-LAYER AIoT RESEARCH STACK**

```mermaid
flowchart LR
    L1["L1 · Reliable Sensing<br/>SensorTrust (C11)<br/>ShiftProof-CSI"] --> L2["L2 · Adaptive Observation<br/>AdaptiveSense · TAIS"]
    L2 --> L3["L3 · Networking, Security & Scheduling<br/>PQ-Slipstream · IoT-MPQUIC-Scheduler<br/>EventGuard-LoRa · NetAdapt-IoT<br/>sqrtw-aoi-csit-artifacts"]
    L3 --> L4["L4 · Edge AI & CPS Validation<br/>SafeAge-ROS2 · ASH-Offload · AgriTinyVision<br/>TinyEdgeBench · EdgeFaultLab<br/>AgriTwin-CPS · Smart-Agriculture-Edge-AI"]
```

<div align="center"><sub>PLAYER SVER0411 · EDGE SYSTEMS BUILDER · PRESS START TO EXPLORE</sub></div>
