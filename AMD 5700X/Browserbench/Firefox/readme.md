
Note: The folders are numbered based on my usual personal testing sequence, rather than alphabetical order.
> **Verification and Documentation Notice**
> This document is a quantitative benchmark archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry and scores is the official YouTube video release linked below.

# SunSpider 1.0.2 Benchmark Report — AMD Ryzen 7 5700X (Mozilla Firefox, OS Optimized)

* **Primary Verification Video:** [5700X Win11 Mozilla Firefox Sunspider1.0.2 BrowserBench Score -Private Window Privacy& Sec(Default)](https://youtu.be/pNPmHG9Kmdk)
* **Total Execution Time:** **58.3ms +/- 4.8%** (Lower is better)

---

## 1. Test Environment & Conditions

* **CPU:** AMD Ryzen 7 5700X (Stock 65W TDP / 76W PPT Limit, No Manual Overclock)
* **Memory:** 16GB DDR4 (JEDEC Standard, Dual Channel)
* **OS:** Windows 11 Pro (64-bit)
* **Browser:** Mozilla Firefox 159.0.1 (64-bit, Private Window, Default Privacy & Security Settings)
* **Benchmark Engine:** SunSpider 1.0.2 JavaScript Benchmark
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio with Real-Time OSDs

---

## 2. Detailed Sub-Test Breakdown

Total score, category summaries, and all 26 individual sub-test results (Means and 95% confidence intervals) captured directly from the verification run:

| Category / Sub-Test | Mean Time | 95% Confidence Interval |
| :--- | :---: | :---: |
| **Total** | **58.3ms** | **+/- 4.8%** |
| **3d (Category Total)** | **8.4ms** | **+/- 9.1%** |
| ↳ cube | 2.9ms | +/- 7.8% |
| ↳ morph | 2.3ms | +/- 15.0% |
| ↳ raytrace | 3.2ms | +/- 14.1% |
| **access (Category Total)** | **5.9ms** | **+/- 13.3%** |
| ↳ binary-trees | 1.0ms | +/- 33.7% |
| ↳ fannkuch | 2.8ms | +/- 16.1% |
| ↳ nbody | 1.1ms | +/- 20.5% |
| ↳ nsieve | 1.0ms | +/- 33.7% |
| **bitops (Category Total)** | **3.8ms** | **+/- 7.9%** |
| ↳ 3bit-bits-in-byte | 0.0ms | +/- NaN% |
| ↳ bits-in-byte | 1.0ms | +/- 0.0% |
| ↳ bitwise-and | 1.0ms | +/- 0.0% |
| ↳ nsieve-bits | 1.8ms | +/- 16.7% |
| **controlflow (Category Total)** | **0.7ms** | **+/- 49.3%** |
| ↳ recursive | 0.7ms | +/- 49.3% |
| **crypto (Category Total)** | **4.6ms** | **+/- 10.9%** |
| ↳ aes | 2.4ms | +/- 15.4% |
| ↳ md5 | 1.2ms | +/- 25.1% |
| ↳ sha1 | 1.0ms | +/- 0.0% |
| **date (Category Total)** | **8.4ms** | **+/- 19.7%** |
| ↳ format-tofte | 4.6ms | +/- 30.4% |
| ↳ format-xparb | 3.8ms | +/- 23.1% |
| **math (Category Total)** | **3.9ms** | **+/- 16.0%** |
| ↳ cordic | 1.1ms | +/- 20.5% |
| ↳ partial-sums | 2.6ms | +/- 19.2% |
| ↳ spectral-norm | 0.2ms | +/- 150.7% |
| **regexp (Category Total)** | **3.4ms** | **+/- 10.9%** |
| ↳ dna | 3.4ms | +/- 10.9% |
| **string (Category Total)** | **19.2ms** | **+/- 13.3%** |
| ↳ base64 | 1.2ms | +/- 25.1% |
| ↳ fasta | 2.4ms | +/- 15.4% |
| ↳ tagcloud | 3.3ms | +/- 10.5% |
| ↳ unpack-code | 10.3ms | +/- 20.4% |
| ↳ validate-input | 2.0ms | +/- 16.8% |

---

## 3. Telemetry & Integrity Notes

* **Isolated Extension-Free Execution:** Executed in a Firefox Private Window under default Privacy & Security settings to eliminate background extension and plugin overhead while maintaining real-world browser protections.
* **Cross-Engine Context:** Direct score comparisons across different browser engines (e.g., Gecko/SpiderMonkey vs. Blink/V8) are not recommended due to fundamental architectural differences.
* **Real-Time Monitoring:** Executed with active on-screen hardware telemetry running throughout the entire session to validate thermal stability, boost behavior, and clean background execution.
* **Purity Standard:** Run without custom `about:config` overrides or third-party tweak utilities, reflecting pure OS-level overhead reduction.
