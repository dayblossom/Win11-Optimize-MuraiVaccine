https://www.youtube.com/watch?v=uohnwIbZEKQ

> **Verification and Documentation Notice**
> This document is a quantitative benchmark archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry and scores is the official YouTube video release linked below.

# MotionMark 1.3.2 Benchmark Report — AMD Ryzen 7 5700X (Mozilla Firefox, OS Optimized)

* **Primary Verification Video:** [5700X Win11 Mozilla Firefox Motionmark1.3.2 BrowserBench Score -Private Window Privacy &Sec(Default)](https://www.youtube.com/watch?v=uohnwIbZEKQ)
* **Overall Score:** **696.56 @ 144fps** (`±3.36%` / Large Screen Desktop)

---

## 1. Test Environment & Conditions

* **CPU:** AMD Ryzen 7 5700X (Stock 65W TDP / 76W PPT Limit, No Manual Overclock)
* **Memory:** 16GB DDR4 (JEDEC Standard, Dual Channel)
* **OS:** Windows 11 Pro (64-bit)
* **Browser:** Mozilla Firefox 159.0.1 (64-bit, Private Window, Default Privacy & Security Settings)
* **Display Target:** 144Hz Native Refresh Rate (`on a large screen (desktop)`)
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio with Real-Time OSDs

---

## 2. Detailed Sub-Test Breakdown

Overall composite score and all 8 individual graphics rendering sub-test scores captured directly from the verification run:

| Test Name | Score | Margin of Error |
| :--- | :---: | :---: |
| **MotionMark 1.3.2 (Overall @ 144fps)** | **696.56** | **±3.36%** |
| **Multiply** | 865.35 | ±0.94% |
| **Canvas Arcs** | 494.95 | ±17.43% |
| **Leaves** | 723.10 | ±0.76% |
| **Paths** | 1582.72 | ±1.73% |
| **Canvas Lines** | 3025.11 | ±1.84% |
| **Images** | 230.11 | ±1.41% |
| **Design** | 192.77 | ±1.10% |
| **Suits** | 842.60 | ±0.38% |

---

## 3. Telemetry & Integrity Notes

* **Isolated Extension-Free Execution:** Executed in a Firefox Private Window under default Privacy & Security settings to eliminate background extension and plugin overhead while maintaining real-world browser protections.
* **Cross-Engine Context:** Direct score comparisons across different browser engines (e.g., Gecko/WebRender vs. Blink/Skia) are not recommended due to fundamental architectural differences in 2D canvas and rasterization pipelines.
* **Purity Standard:** Run without custom `about:config` overrides or third-party tweak utilities, reflecting pure OS-level overhead reduction.


