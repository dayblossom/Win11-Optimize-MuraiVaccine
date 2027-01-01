> [!NOTE]
> **Verification & Documentation Notice**
> * The YouTube link below is recorded in an **unedited, one-take** format.
> * The text below is an adapted version of the original YouTube video description, so certain details may have been added or omitted.
> * Because locating original raw files can be difficult, minor discrepancies in detailed figures may occasionally occur. **The linked YouTube video always serves as the primary source of truth.**

# AMD Ryzen 7 5700X - Kraken 1.1 JavaScript Benchmark (Episode #3)

Mozilla's real-world JavaScript workload benchmark measuring extreme execution latency across AI, audio processing, image filtering, JSON parsing, and cryptography (**lower ms is better**).

## 📺 Verification Video
* **YouTube:** [5700X: Win11 Test #3 Kraken 1.1 Browserbench Score - OS Optimized](https://youtu.be/hnCtnWcBLo0)
* **Direct URL:** https://youtu.be/hnCtnWcBLo0
* **Test Date:** October 26, 2026

## 📊 Overall Benchmark Results

| Metric | Execution Time | Confidence Interval | Hardware Telemetry (HWiNFO64 Max) |
| :--- | :--- | :--- | :--- |
| **Kraken 1.1 Total Time** | **382.2 ms** *(Lower is better)* | `±0.7%` | Max PPT: 65.87W / Max Temp: 61.8°C / Peak Clock: 4,650 MHz |

### Full Workload Latency Breakdown

| Category / Sub-Test | Mean Time | 95% Confidence |
| :--- | :--- | :--- |
| **ai (Subtotal)** | **35.6 ms** | `±1.0%` |
| └ `astar` | 35.6 ms | `±1.0%` |
| **audio (Subtotal)** | **98.6 ms** | `±0.9%` |
| └ `beat-detection` | 24.5 ms | `±3.4%` |
| └ `dft` | 36.5 ms | `±1.0%` |
| └ `fft` | 16.2 ms | `±1.9%` |
| └ `oscillator` | 21.4 ms | `±2.3%` |
| **imaging (Subtotal)** | **131.0 ms** | `±0.9%` |
| └ `gaussian-blur` | 51.9 ms | `±0.6%` |
| └ `darkroom` | 57.5 ms | `±1.2%` |
| └ `desaturate` | 21.6 ms | `±2.3%` |
| **json (Subtotal)** | **20.4 ms** | `±3.6%` |
| └ `parse-financial` | 8.8 ms | `±3.4%` |
| └ `stringify-tinderbox` | 11.6 ms | `±3.2%` |
| **stanford (Subtotal)** | **76.6 ms** | `±1.5%` |
| └ `crypto-aes` | 21.6 ms | `±2.3%` |
| └ `crypto-ccm` | 19.3 ms | `±1.8%` |
| └ `crypto-pbkdf2` | 25.3 ms | `±2.3%` |
| └ `crypto-sha256-iterative` | 10.4 ms | `±3.5%` |

## ⚙️ Test Conditions
* **Browser:** Google Chrome 156.0.8078.48 (Official Build / 64-bit / Incognito Mode)
* **Power & Tuning:** Stock 65W TDP (76W PPT Limit / No Boost Override) + OS Optimization
* **Monitoring:** Core Temp 1.18 & HWiNFO64 sensors active during the run for real-time telemetry
* **Capture:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio
* **Security:** Antivirus / Ransomware Shield / Firewall active

## 🖥️ System Specifications
* **CPU:** AMD Ryzen 7 5700X (8 Cores, 16 Threads / Stock 76W PPT Limit)
* **Motherboard:** MSI X470 GAMING PLUS MAX (MS-7B79)
* **RAM:** 16GB (8GB×2) DDR4-3200 (Stock JEDEC 1600 MHz / CL22-22-22-52-74 / No XMP)
* **GPU:** NVIDIA GeForce RTX 3070 8GB
* **OS:** Windows 11 Pro 24H2 (64-bit / Optimized)

> *"While my hardware is moving further and further away from the latest high-end specs, I wanted to document what is still possible through pure software optimization and meticulous tweaking. Every run has been recorded with multiple OSDs to ensure maximum objectivity and real-time monitoring."*

