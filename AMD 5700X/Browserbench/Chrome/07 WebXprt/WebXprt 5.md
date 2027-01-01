> **Verification and Documentation Notice**
> This document is a quantitative benchmark archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry and scores is the official YouTube video release linked below.

# WebXPRT 5 Benchmark Report — AMD Ryzen 7 5700X (OS Optimized)

* **Primary Verification Video:** [Arcadia of My 5700X 🏴‍☠️ Ryzen 5700X WebXPRT 5 BrowserBench Score OS Optimized](https://youtu.be/88Y-voUBM58)
* **Overall Score:** **96** (Test ID: `7583` / Confidence Interval: `±0%`)

---

## 1. Test Environment & Conditions

* **CPU:** AMD Ryzen 7 5700X (Stock 65W TDP / 76W PPT Limit, No Manual Overclock)
* **Memory:** 16GB DDR4 (JEDEC Standard, Dual Channel)
* **OS:** Windows 11 Pro (64-bit)
* **Browser:** Google Chrome 156.0.8078.48 (Official Build, 64-bit, Incognito Mode, Default Flags)
* **Benchmark Engine:** WebXPRT 5 v5.0.1
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio with Real-Time OSDs (HWiNFO64, Core Temp)

---

## 2. Detailed Workload Breakdown

Overall composite score and all 7 individual HTML5/AI workload execution times captured directly from the verification run (lower execution time in `ms` indicates faster performance):

| Workload | Execution Time (ms) | Interval |
| :--- | :---: | :---: |
| **Overall Score** | **96** | **±0%** |
| **Video background blur with AI** | 2218.33 | 0.57% |
| **Detect faces with AI** | 495.55 | 0.69% |
| **Image classification with AI** | 479.22 | 0.47% |
| **Document scan with AI** | 1421.69 | 0.39% |
| **Photo effects** | 547.93 | 0.54% |
| **School science project** | 791.04 | 0.57% |
| **Homework spell check** | 1516.02 | 1.02% |

---

## 3. Telemetry & Integrity Notes

* **Engine Baseline Consistency:** Recorded on Chrome 156 prior to subsequent Chromium 2D canvas synchronization and ANGLE/Dawn security boundary patch overhead increases, preserving an accurate baseline for pure OS-level optimization.
* **Real-Time Monitoring:** Executed with active on-screen hardware telemetry (HWiNFO64 and Core Temp) running throughout the entire session, demonstrating consistent score retention even under simultaneous capture and sensor overhead.
* **Purity Standard:** Run in a clean Incognito session without custom browser flags or third-party tweak utilities, reflecting pure OS-level overhead reduction.

