> **Verification and Documentation Notice**
> This document is a quantitative benchmark archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry and scores is the official YouTube video release linked below.

# ARES-6 1.0.1 Benchmark Report — AMD Ryzen 7 5700X (OS Optimized)

* **Primary Verification Video:** [[BACKEND_STATUS] Keep it as you are Ryzen 5700X Test ARES 6 1.0.1 Score BrowserBench OS Optimized](https://youtu.be/eqZhX72HfNA)
* **Overall Execution Time:** **6.60ms ±0.47** (Lower is better)

---

## 1. Test Environment & Conditions

* **CPU:** AMD Ryzen 7 5700X (Stock 65W TDP / 76W PPT Limit, No Manual Overclock)
* **Memory:** 16GB DDR4 (JEDEC Standard, Dual Channel)
* **OS:** Windows 11 Pro (64-bit)
* **Browser:** Google Chrome 156.0.8078.48 (Official Build, 64-bit, Incognito Mode, Default Flags)
* **Benchmark Engine:** ARES-6 1.0.1
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio with Real-Time OSDs (HWiNFO64, Core Temp)

---

## 2. Detailed Sub-Test Breakdown

Overall composite score and all 4 individual JavaScript workload metrics (`First Iteration`, `Worst 4 Iterations`, and `Average`) captured directly from the verification run:

| Workload | Metric | Execution Time | Margin of Error |
| :--- | :--- | :---: | :---: |
| **Overall** | **Composite Score** | **6.60ms** | **±0.47** |
| **Air** | First Iteration | 10.64ms | ±5.34 |
| **Air** | Worst 4 Iterations | 6.55ms | ±0.39 |
| **Air** | Average | 2.18ms | ±0.10 |
| **Basic** | First Iteration | 6.03ms | ±0.84 |
| **Basic** | Worst 4 Iterations | 3.36ms | ±0.14 |
| **Basic** | Average | 2.24ms | ±0.04 |
| **Babylon** | First Iteration | 10.36ms | ±1.95 |
| **Babylon** | Worst 4 Iterations | 3.19ms | ±0.17 |
| **Babylon** | Average | 1.75ms | ±0.05 |
| **ML** | First Iteration | 31.18ms | ±0.58 |
| **ML** | Worst 4 Iterations | 24.84ms | ±0.73 |
| **ML** | Average | 23.74ms | ±0.17 |

---

## 3. Telemetry & Integrity Notes

* **JIT Warm-up & Steady-State Efficiency:** Rapid convergence from initial iteration to steady-state average across `Air` (`2.18ms`), `Basic` (`2.24ms`), and `Babylon` (`1.75ms`) demonstrates minimal OS thread scheduling latency and clean V8 JIT compilation throughput.
* **Real-Time Monitoring:** Executed with active on-screen hardware telemetry (HWiNFO64 and Core Temp) running throughout the entire session, validating consistent execution times even under simultaneous QHD 60fps capture and sensor overhead.
* **Purity Standard:** Run in a clean Incognito session without custom browser flags or third-party tweak utilities, reflecting pure OS-level overhead reduction.
