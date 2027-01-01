> **Verification and Documentation Notice**
> This document is a quantitative benchmark archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry and scores is the official YouTube video release linked below.

# SunSpider 1.0.2 Benchmark Report — AMD Ryzen 7 5700X (OS Optimized)

* **Primary Verification Video:** [5700X: Win11 Test #6 SunSpider 1.0.2 Browserbench Score - OS Optimized]
* https://youtu.be/bA48PjpZHMk
* **Total Execution Time:** **51.9ms +/- 1.4%** (Lower is better)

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

Total score, category summaries, and all 26 individual sub-test results (Means and 95% confidence intervals) captured directly from the verification run:

| Category / Sub-Test | Mean Time | 95% Confidence Interval |
| :--- | :---: | :---: |
| **Total** | **51.9ms** | **+/- 1.4%** |
| **3d (Category Total)** | **10.0ms** | **+/- 0.0%** |
| ↳ cube | 2.0ms | +/- 0.0% |
| ↳ morph | 6.0ms | +/- 0.0% |
| ↳ raytrace | 2.0ms | +/- 0.0% |
| **access (Category Total)** | **7.1ms** | **+/- 3.2%** |
| ↳ binary-trees | 1.0ms | +/- 0.0% |
| ↳ fannkuch | 3.0ms | +/- 0.0% |
| ↳ nbody | 2.0ms | +/- 0.0% |
| ↳ nsieve | 1.1ms | +/- 20.5% |
| **bitops (Category Total)** | **4.0ms** | **+/- 0.0%** |
| ↳ 3bit-bits-in-byte | 0.0ms | +/- NaN% |
| ↳ bits-in-byte | 1.0ms | +/- 0.0% |
| ↳ bitwise-and | 1.0ms | +/- 0.0% |
| ↳ nsieve-bits | 2.0ms | +/- 0.0% |
| **controlflow (Category Total)** | **1.0ms** | **+/- 0.0%** |
| ↳ recursive | 1.0ms | +/- 0.0% |
| **crypto (Category Total)** | **4.0ms** | **+/- 0.0%** |
| ↳ aes | 2.0ms | +/- 0.0% |
| ↳ md5 | 1.0ms | +/- 0.0% |
| ↳ sha1 | 1.0ms | +/- 0.0% |
| **date (Category Total)** | **2.1ms** | **+/- 10.8%** |
| ↳ format-tofte | 1.1ms | +/- 20.5% |
| ↳ format-xparb | 1.0ms | +/- 0.0% |
| **math (Category Total)** | **7.5ms** | **+/- 5.0%** |
| ↳ cordic | 1.5ms | +/- 25.1% |
| ↳ partial-sums | 5.0ms | +/- 0.0% |
| ↳ spectral-norm | 1.0ms | +/- 0.0% |
| **regexp (Category Total)** | **1.9ms** | **+/- 11.9%** |
| ↳ dna | 1.9ms | +/- 11.9% |
| **string (Category Total)** | **14.3ms** | **+/- 3.4%** |
| ↳ base64 | 1.0ms | +/- 0.0% |
| ↳ fasta | 2.1ms | +/- 10.8% |
| ↳ tagcloud | 3.1ms | +/- 7.3% |
| ↳ unpack-code | 6.1ms | +/- 6.7% |
| ↳ validate-input | 2.0ms | +/- 0.0% |

---

## 3. Telemetry & Integrity Notes

* **Zero-Latency Anomaly Execution:** Sub-millisecond resolution tasks (such as `3bit-bits-in-byte` registering at `0.0ms` and multiple core loops locking at `1.0ms +/- 0.0%`) demonstrate minimal OS scheduling jitter and instantaneous single-thread burst responsiveness.
* **Real-Time Monitoring:** During the test execution, HWiNFO64 and Core Temp remained active on-screen to validate thermal stability, boost clock behavior, and clean background execution.
* **Purity Standard:** Executed in a clean Incognito session without custom browser flags or third-party tweak utilities, reflecting pure OS-level overhead reduction.

