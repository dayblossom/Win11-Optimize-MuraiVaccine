> **Verification and Documentation Notice**
> This document is a quantitative benchmark archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry and scores is the official YouTube video release linked below.

# Kraken 1.1 Benchmark Report — AMD Ryzen 7 5700X (Mozilla Firefox, OS Optimized)

* **Primary Verification Video:** [5700X Win11 Mozilla Firefox Kraken 1.1 BrowserBench Score - Private Window Privacy & Sec (Default)](https://www.youtube.com/watch?v=hwLw3fIK3rs)
* **Total Execution Time:** **489.0ms +/- 1.9%** (Sub-500ms execution / Lower is better)

---

## 1. Test Environment & Conditions

* **CPU:** AMD Ryzen 7 5700X (Stock 65W TDP / 76W PPT Limit, No Manual Overclock)
* **Memory:** 16GB DDR4 (JEDEC Standard, Dual Channel)
* **OS:** Windows 11 Pro (64-bit)
* **Browser:** Mozilla Firefox 159.0.1 (64-bit, Private Window, Default Privacy & Security Settings)
* **Benchmark Engine:** Kraken JavaScript Benchmark 1.1
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio with Real-Time OSDs (HWiNFO64, Core Temp)

---

## 2. Detailed Sub-Test Breakdown

Total score, category summaries, and all 14 individual sub-test results (Means and 95% confidence intervals) captured directly from the verification run:

| Category / Sub-Test | Mean Time | 95% Confidence Interval |
| :--- | :---: | :---: |
| **Total** | **489.0ms** | **+/- 1.9%** |
| **ai (Category Total)** | **58.6ms** | **+/- 8.8%** |
| ↳ astar | 58.6ms | +/- 8.8% |
| **audio (Category Total)** | **144.1ms** | **+/- 4.2%** |
| ↳ beat-detection | 48.2ms | +/- 8.2% |
| ↳ dft | 35.3ms | +/- 1.8% |
| ↳ fft | 31.3ms | +/- 7.8% |
| ↳ oscillator | 29.3ms | +/- 1.1% |
| **imaging (Category Total)** | **173.0ms** | **+/- 3.0%** |
| ↳ gaussian-blur | 59.4ms | +/- 1.0% |
| ↳ darkroom | 54.7ms | +/- 0.9% |
| ↳ desaturate | 58.9ms | +/- 9.2% |
| **json (Category Total)** | **20.8ms** | **+/- 2.5%** |
| ↳ parse-financial | 8.6ms | +/- 4.3% |
| ↳ stringify-tinderbox | 12.3ms | +/- 2.6% |
| **stanford (Category Total)** | **92.4ms** | **+/- 2.0%** |
| ↳ crypto-aes | 23.5ms | +/- 2.6% |
| ↳ crypto-ccm | 19.0ms | +/- 3.1% |
| ↳ crypto-pbkdf2 | 35.8ms | +/- 3.3% |
| ↳ crypto-sha256-iterative | 14.1ms | +/- 4.4% |

---

## 3. Telemetry & Integrity Notes

* **Sub-500ms SpiderMonkey Execution:** Achieving `489.0ms` (`< 500ms`) in a stock-clocked 65W TDP environment without custom `about:config` overrides highlights strong SpiderMonkey JIT responsiveness and low OS-level thread scheduling overhead across audio DSP (`144.1ms`) and imaging filters (`173.0ms`).
* **Cross-Engine Context:** Direct score comparisons across different browser engines (e.g., Gecko/SpiderMonkey vs. Blink/V8) are not recommended due to fundamental architectural differences.
* **Real-Time Monitoring:** Executed with active on-screen hardware telemetry (HWiNFO64 and Core Temp) running throughout the entire session to validate thermal stability, boost behavior, and clean background execution.
* **Purity Standard:** Run in a clean Private Window without custom browser flags or third-party tweak utilities, reflecting pure OS-level overhead reduction.


