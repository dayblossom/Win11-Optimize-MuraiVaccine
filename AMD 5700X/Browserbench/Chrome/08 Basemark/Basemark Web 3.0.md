https://www.youtube.com/watch?v=dS-hitIOX5g

> **Verification and Documentation Notice**
> This document is a quantitative benchmark archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry and scores is the official YouTube video release linked below.

# Basemark Web 3.0 Benchmark Report — AMD Ryzen 7 5700X (OS Optimized)

* **Primary Verification Video:** [[SYSTEM_LOG] Condition Green:Stable - 5700X Test Basemark Web 3.0 Score BrowserBench OS Optimized](https://youtu.be/dS-hitIOX5g)
* **Overall Score:** **2,671** (Result ID: `9128290`)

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

Overall composite score and all 16 individual sub-test results captured directly from the verification run:

| Sub-Test | Score |
| :--- | :---: |
| **Basemark Web 3.0 (Overall)** | **2671** |
| **Resize Capabilities** | 75.86 |
| **Array Test** | 5334.83 |
| **libcase Test** | 1142.81 |
| **Built-in Objects Test** | 1203.26 |
| **WebGL 1.0.2 Test** | 16664.05 |
| **WebGL 2.0 Test** | 10745.06 |
| **Shader Pipeline Test** | 3416.29 |
| **Draw-call Stress Test** | 8074.88 |
| **Geometry Stress Test** | 7154.20 |
| **Canvas Test** | 1320.13 |
| **SVG Test** | 998.76 |
| **jQuery Test** | 1121.15 |
| **AngularJS Test** | 1645.98 |
| **Backbone.js Test** | 2000.23 |
| **Crunch Test** | 1722.19 |
| **DOM Search Test** | 1360.62 |

---

## 3. Telemetry & Integrity Notes

* **Graphics & DOM Execution Stability:** High throughput across WebGL 1.0.2 (`16,664.05`), WebGL 2.0 (`10,745.06`), and draw-call/geometry stress tests confirms minimal browser-to-GPU pipeline overhead under pure OS optimization.
* **Real-Time Monitoring:** Executed with active on-screen hardware telemetry (HWiNFO64 and Core Temp) running throughout the entire session, demonstrating consistent score retention even under simultaneous QHD 60fps capture and sensor overhead.
* **Purity Standard:** Run in a clean Incognito session without custom browser flags or third-party tweak utilities, reflecting pure OS-level overhead reduction.
