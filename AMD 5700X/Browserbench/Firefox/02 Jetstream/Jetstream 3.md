> **Verification and Documentation Notice**
> This document is a quantitative benchmark archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry and scores is the official YouTube video release linked below.

# JetStream 3.0 Benchmark Report — AMD Ryzen 7 5700X (Mozilla Firefox, OS Optimized)

* **Primary Verification Video:** [5700X Win11 Mozilla Firefox Jetstream3 BrowserBench Score - Private Window Privacy & Sec (Default)](https://www.youtube.com/watch?v=ssI_g5Uxjw8)
* **Overall Score:** **163.31**

---

## 1. Test Environment & Conditions

* **CPU:** AMD Ryzen 7 5700X (Stock 65W TDP / 76W PPT Limit, No Manual Overclock)
* **Memory:** 16GB DDR4 (JEDEC Standard, Dual Channel)
* **OS:** Windows 11 Pro (64-bit)
* **Browser:** Mozilla Firefox 159.0.1 (64-bit, Private Window, Default Privacy & Security Settings)
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio with Real-Time OSDs (HWiNFO64, Core Temp)

---

## 2. Detailed Sub-Test Breakdown (All 77 Workloads)

Overall composite score and all 77 individual JavaScript / WebAssembly sub-test scores captured directly from the verification run (higher score is better):

| Workload | Score | First | Worst | Average |
| :--- | :---: | :---: | :---: | :---: |
| **Overall Composite Score** | **163.31** | **130.67** | **177.53** | **233.83** |
| **zlib-wasm** | 131.30 | 119.45 | 135.74 | 139.61 |
| **WSL** | 1.85 | 3.21 (Stdlib) | 1.07 (MainRun) | — |
| **web-ssr** | 194.87 | 193.95 | 184.81 | 206.45 |
| **validatorjs** | 444.78 | 128.60 | 593.82 | 1152.21 |
| **UniPoker** | 742.91 | 606.80 | 798.08 | 846.69 |
| **typescript-lib** | 4.12 | 4.12 | — | — |
| **tsf-wasm** | 242.88 | 193.35 | 257.86 | 287.37 |
| **transformersjs-bert-wasm** | 96.40 | 21.79 | 198.37 | 207.26 |
| **threejs** | 45.29 | 11.75 | 84.43 | 93.65 |
| **sync-fs** | 284.38 | 272.93 | 277.67 | 303.47 |
| **Sunspider** | 680.45 | 599.41 | 651.05 | 807.34 |
| **stanford-crypto-sha256** | 825.58 | 617.28 | 906.62 | 1005.48 |
| **stanford-crypto-pbkdf2** | 737.83 | 776.40 | 714.29 | 724.30 |
| **stanford-crypto-aes** | 592.14 | 478.93 | 641.03 | 676.27 |
| **sqlite3-wasm** | 101.67 | 77.40 | 114.10 | 118.99 |
| **splay** | 191.37 | 384.62 | 59.35 | 307.02 |
| **source-map-wtb** | 223.82 | 322.16 | 106.36 | 327.23 |
| **segmentation** | 79.00 | 53.81 | 94.41 | 97.05 |
| **richards-wasm** | 270.01 | 264.55 | 266.60 | 279.13 |
| **richards** | 679.01 | 605.33 | 697.35 | 741.62 |
| **regexp-octane** | 434.97 | 626.57 | 192.05 | 683.92 |
| **raytrace-public-class-fields** | 259.12 | 209.56 | 280.19 | 296.32 |
| **raytrace-private-class-fields** | 178.26 | 148.54 | 190.66 | 200.01 |
| **raytrace** | 341.31 | 281.85 | 364.56 | 386.96 |
| **proxy-vue** | 545.44 | 452.90 | 309.79 | 1156.60 |
| **proxy-mobx** | 1316.64 | 549.45 | 1599.15 | 2597.68 |
| **prismjs-startup-es6** | 352.81 | 249.50 | 300.03 | 586.68 |
| **prettier-wtb** | 61.16 | 40.27 | 66.87 | 84.94 |
| **postcss-wtb** | 38.48 | 31.04 | 41.81 | 43.90 |
| **pdfjs** | 305.89 | 210.44 | 332.89 | 408.59 |
| **OfflineAssembler** | 212.99 | 188.54 | 176.43 | 290.49 |
| **octane-code-load** | 1344.69 | 1033.06 | 1468.43 | 1602.82 |
| **navier-stokes** | 887.48 | 538.79 | 1100.11 | 1179.29 |
| **multi-inspector-code-load** | 267.60 | 270.86 | 248.94 | 284.20 |
| **mobx-startup** | 100.35 | 111.51 | 84.26 | 107.54 |
| **ML** | 64.85 | 60.39 | 66.67 | 67.73 |
| **mandreel** | 100.60 | 72.44 | 113.03 | 124.32 |
| **lazy-collections** | 161.75 | 40.56 | 303.21 | 344.13 |
| **Kotlin-compose-wasm** | 4.64 | 4.23 | 4.61 | 5.13 |
| **json-stringify-inspector** | 417.88 | 416.67 | 416.67 | 420.32 |
| **json-parse-inspector** | 75.09 | 218.91 | 16.26 | 118.96 |
| **jsdom-d3-startup** | 16.37 | 14.22 | 16.52 | 18.66 |
| **js-tokens** | 356.49 | 279.02 | 379.79 | 427.53 |
| **j2cl-box2d-wasm** | 178.28 | 152.72 | 184.64 | 200.96 |
| **hash-map** | 396.59 | 405.84 | 299.22 | 513.67 |
| **gbemu** | 212.85 | 123.95 | 251.95 | 308.81 |
| **gaussian-blur** | 530.49 | 512.30 | 496.28 | 587.21 |
| **FlightPlanner** | 817.38 | 511.25 | 959.69 | 1113.02 |
| **first-inspector-code-load** | 246.84 | 270.27 | 203.79 | 273.06 |
| **esprima-next-wtb** | 47.53 | 49.43 | 39.60 | 54.85 |
| **espree-wtb** | 44.39 | 36.20 | 39.90 | 60.56 |
| **earley-boyer** | 651.88 | 311.33 | 823.72 | 1080.17 |
| **doxbee-promise** | 88.12 | 99.13 | 70.52 | 97.89 |
| **doxbee-async** | 134.64 | 142.21 | 117.04 | 146.63 |
| **dotnet-interp-wasm** | 14.37 | 10.96 | 16.29 | 16.63 |
| **dotnet-aot-wasm** | 38.33 | 27.71 | 43.66 | 46.56 |
| **delta-blue** | 742.17 | 449.64 | 819.00 | 1110.07 |
| **Dart-flute-todomvc-wasm** | 31.18 | 27.69 | 31.58 | 34.66 |
| **crypto** | 1132.80 | 919.12 | 1184.83 | 1334.86 |
| **chai-wtb** | 194.00 | 137.44 | 194.02 | 273.82 |
| **cdjs** | 123.66 | 120.60 | 114.89 | 136.48 |
| **Box2D** | 477.91 | 205.09 | 631.71 | 842.54 |
| **bomb-workers** | 118.71 | 129.13 | 107.34 | 120.70 |
| **bigint-noble-ed25519** | 82.26 | 75.71 | 80.25 | 91.61 |
| **Basic** | 985.08 | 576.04 | 1172.33 | 1415.52 |
| **babylonjs-startup-es6** | 28.71 | 24.51 | 30.63 | 31.51 |
| **babylonjs-scene-es6** | 43.68 | 62.89 | 36.41 | 36.41 |
| **babylon-wtb** | 59.04 | 44.96 | 64.09 | 71.42 |
| **Babylon** | 604.23 | 347.22 | 523.01 | 1214.73 |
| **babel-wtb** | 103.98 | 68.05 | 112.36 | 147.05 |
| **babel-minify-wtb** | 72.68 | 51.62 | 75.55 | 98.45 |
| **async-fs** | 85.69 | 80.75 | 84.03 | 92.72 |
| **argon2-wasm** | 187.64 | 177.68 | 191.91 | 193.76 |
| **Air** | 618.97 | 303.03 | 549.45 | 1424.26 |
| **ai-astar** | 769.09 | 819.67 | 597.37 | 929.08 |
| **acorn-wtb** | 34.62 | 28.62 | 34.50 | 42.00 |
| **8bitbench-wasm** | 29.18 | 28.56 | 29.43 | 29.57 |

---

## 3. Telemetry & Integrity Notes

* **Isolated Extension-Free Execution:** Executed in a Firefox Private Window under default Privacy & Security settings to eliminate background extension and plugin overhead while maintaining real-world browser protections.
* **Cross-Engine Context:** Direct score comparisons across different browser engines (e.g., Gecko/SpiderMonkey vs. Blink/V8) are not recommended due to fundamental architectural differences.
* **Real-Time Monitoring:** Executed with active on-screen hardware telemetry (HWiNFO64 and Core Temp) running throughout the entire session to validate thermal stability, boost behavior, and clean background execution.
* **Purity Standard:** Run without custom `about:config` overrides or third-party tweak utilities, reflecting pure OS-level overhead reduction.
