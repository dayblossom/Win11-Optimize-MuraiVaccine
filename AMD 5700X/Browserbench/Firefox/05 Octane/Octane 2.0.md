> **Verification and Documentation Notice**
> This document is a quantitative benchmark archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry and scores is the official YouTube video release linked below.

# Octane 2.0 Benchmark Report — AMD Ryzen 7 5700X (Mozilla Firefox, OS Optimized)

* **Primary Verification Video:** [5700X Win11 Mozilla Firefox Octane 2.0 BrowserBench Score - Private Window Privacy & Sec (Default)](https://youtu.be/xDnekXsf5qA)
* **Overall Score:** **53,564**

---

## 1. Test Environment & Conditions

* **CPU:** AMD Ryzen 7 5700X (Stock 65W TDP / 76W PPT Limit, No Manual Overclock)
* **Memory:** 16GB DDR4 (JEDEC Standard, Dual Channel)
* **OS:** Windows 11 Pro (64-bit)
* **Browser:** Mozilla Firefox 159.0.1 (64-bit, Private Window, Default Privacy & Security Settings)
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio with Real-Time OSDs (HWiNFO64, Core Temp)

---

## 2. Detailed Sub-Test Breakdown

Overall composite score and all 17 individual sub-test scores captured directly from the verification run:

| Sub-Test | Category | Score |
| :--- | :--- | :---: |
| **Octane Score (Overall)** | **Geometric Mean** | **53,564** |
| **Richards** | Core language features | 27,052 |
| **Deltablue** | Core language features | 26,087 |
| **Crypto** | Bit & Math operations | 32,847 |
| **Raytrace** | Core language features | 51,847 |
| **EarleyBoyer** | Memory & GC | 68,419 |
| **Regexp** | Strings & arrays | 14,189 |
| **Splay** | Memory & GC | 35,553 |
| **SplayLatency** | GC latency | 39,142 |
| **NavierStokes** | Strings & arrays | 34,691 |
| **pdf.js** | Strings & arrays | 76,997 |
| **Mandreel** | Virtual machine | 45,801 |
| **MandreelLatency** | Compiler latency | 180,813 |
| **GB Emulator** | Virtual machine | 142,309 |
| **CodeLoad** | Loading & Parsing | 55,827 |
| **Box2DWeb** | Bit & Math operations | 92,801 |
| **zlib** | asm.js | 82,692 |
| **Typescript** | Virtual machine & GC | 113,208 |

---

## 3. Telemetry & Integrity Notes

* **Isolated Extension-Free Execution:** Executed in a Firefox Private Window under default Privacy & Security settings to eliminate background extension and plugin overhead while maintaining real-world browser protections.
* **Cross-Engine Context:** Direct score comparisons across different browser engines (e.g., Gecko/SpiderMonkey vs. Blink/V8) are not recommended due to fundamental architectural differences.
* **Real-Time Monitoring:** Executed with active on-screen hardware telemetry (HWiNFO64 and Core Temp) running throughout the entire session to validate thermal stability, boost behavior, and clean background execution.
* **Purity Standard:** Run without custom `about:config` overrides or third-party tweak utilities, reflecting pure OS-level overhead reduction.
