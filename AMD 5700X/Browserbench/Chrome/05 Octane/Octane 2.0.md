> **Verification and Documentation Notice**
> This document is a quantitative benchmark archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry and scores is the official YouTube video release linked below.

# Octane 2.0 Benchmark Report — AMD Ryzen 7 5700X (OS Optimized)

* **Primary Verification Video:** [5700X: Win11 Test #4 Octane 2.0 Browserbench Score - OS Optimized]
* https://youtu.be/MYu7Zmjh9nY
* **Overall Score:** **95,033**

---

## 1. Test Environment & Conditions

* **CPU:** AMD Ryzen 7 5700X (Stock 65W TDP / 76W PPT Limit, No Manual Overclock)
* **Memory:** 16GB DDR4 (JEDEC Standard, Dual Channel)
* **OS:** Windows 11 Pro (64-bit)
* **Browser:** Google Chrome 156.0.8078.48 (Official Build, 64-bit, Incognito Mode, Default Flags)
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio with Real-Time OSDs (HWiNFO64, Core Temp)

---

## 2. Detailed Sub-Test Breakdown

Overall composite score and all 17 sub-test scores captured directly from the verification run:

| Sub-Test | Category | Score |
| :--- | :--- | :---: |
| **Octane Score (Overall)** | **Geometric Mean** | **95,033** |
| **Richards** | Core language features | 54,100 |
| **Deltablue** | Core language features | 140,997 |
| **Crypto** | Bit & Math operations | 61,565 |
| **Raytrace** | Core language features | 161,466 |
| **EarleyBoyer** | Memory & GC | 118,586 |
| **Regexp** | Strings & arrays | 15,259 |
| **Splay** | Memory & GC | 64,199 |
| **SplayLatency** | GC latency | 72,074 |
| **NavierStokes** | Strings & arrays | 56,095 |
| **pdf.js** | Strings & arrays | 112,499 |
| **Mandreel** | Virtual machine | 73,110 |
| **MandreelLatency** | Compiler latency | 262,379 |
| **GB Emulator** | Virtual machine | 169,351 |
| **CodeLoad** | Loading & Parsing | 115,913 |
| **Box2DWeb** | Bit & Math operations | 152,899 |
| **zlib** | asm.js | 85,948 |
| **Typescript** | Virtual machine & GC | 212,156 |

---

## 3. Telemetry & Integrity Notes

* **Real-Time Monitoring:** During the burst workload, real-time hardware sensors (HWiNFO64 and Core Temp) remained active on-screen to verify thermal stability, clock behavior, and zero background interference.
* **Purity Standard:** Executed in a clean Incognito session without custom browser flags or third-party tweak utilities, reflecting pure OS-level overhead reduction.
