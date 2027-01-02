In cooking, the quality of raw ingredients is undeniably an essential condition for the flavor a chef creates.
Yet, just as there are many ways to prepare and refine food to bring out its taste, standard hardware benchmarks focus on the raw excellence of the ingredients themselves—whereas this archive represents a gamer's exploration of bringing out the best flavor from limited ingredients through Windows OS optimizations and tweaks.
This is why I stepped beyond hardware benchmarks to experience browser benchmarks and write down these records.
While mistakes may exist due to a lack of theoretical depth, I state clearly that there is zero artificial manipulation in any of these results.

All documentation and results in this repository are written and updated only after the corresponding unedited recordings have been uploaded to the YouTube channel @DayBlossomSR. https://www.youtube.com/channel/UCyTq8dn2if1MZ7Ef70OyiUg/


### Current Test Systems (2 PCs)
* **Main PC:** Ryzen 7 5700X, DDR4 16GB, MSI X470, RTX 3070
* **Second PC:** Xeon E3-1230v2, DDR3 16GB, ASRock Z77, RX 580

Both systems run without any manual clock overclocking or custom memory timing adjustments.
Detailed hardware specifications for each test are also documented in the linked YouTube archives within the subfolders.

### Environment & Recording Setup
* **OS:** Windows 11 Pro (24H2)
* **Web Browsers:** Please refer to the individual test results in the subfolders for specific browser versions.
* **Recording Software:** Recorded via OBS using each PC's native resolution (QHD / FHD).
* **Verification & Transparency:** Uploaded to YouTube as unedited, single-take recordings with hardware monitoring tools such as HWiNFO64 displayed on-screen to ensure objectivity.


### Why System Tray Programs Are Running During Recording
* Because these systems are used for everyday home and multimedia tasks, I prefer not to artificially close system tray programs just to chase higher benchmark scores. Moreover, since I immediately return to normal web browsing and gaming right after recording, avoiding the hassle of restarting those programs every time is another practical reason.


### About the Benchmark Scores
* While peak scores achieved under unrecorded conditions are kept privately for personal reference, the YouTube archives linked in the subfolders represent unedited recordings that met my own minimum baseline criteria.
* Once again, I am documenting these results because my OS optimizations—with no overclocking applied, as noted in the system specifications above—yielded better scores than the general averages commonly found online.


### Current & Planned Benchmark Suites
These are the personal test categories and results currently documented or planned for future archiving (using the latest version of each benchmark as of December 10, 2026).

* **Web Browsers:** Chrome, Firefox
* **System Benchmarks:** Geekbench 7, SilverBench
* **Browser Benchmarks:** Speedometer 3.1, JetStream 3, MotionMark 1.3.2, Kraken 1.1, Octane 2.0, SunSpider 1.0.2, WebXPRT 5, Basemark Web 3.0, Ares-6 1.0.2, and Combined Stress Tests
* **Browser VSYNC Benchmarks:** Browser VSYNC Benchmarks (using vsynctester.com) & In-Browser Application Tests

*Note: All benchmark plans and test suites listed above are subject to change.*

### Archive Log - Completed Tests (Pre-Repo & Initial Setup)
*Note: Listed by category regardless of recording order (recording dates do not match YouTube upload dates). Detailed results and environments are documented in each subfolder and the linked YouTube descriptions.*

<details>
<summary><b>[2026-12-14]</b> 0. HW Benchmarks (AMD 5700X) — Geekbench 7, SilverBench <b>[Complete]</b></summary>
<br>

- **Complete** - Geekbench 7 (Tested as a hardware benchmark reflecting OS scheduling management)
- **Complete** - SilverBench (Browser-based benchmark used as a hardware comparison baseline)

</details>

<details>
<summary><b>[2026-12-14]</b> 1. Browser Benchmarks (AMD 5700X & Intel 1230v2) — Chrome, Firefox <b>[Complete]</b></summary>
<br>

**AMD 5700X - Chrome**
- **1-5700X-chrome-A**
  - **Complete** - Chrome Single Suite: 1. Speedometer 3.1, 2. JetStream 3, 3. MotionMark 1.3.2, 4. Kraken 1.1, 5. Octane 2.0, 6. SunSpider 1.0.2, 7. WebXPRT 5, 8. Basemark Web 3.0, 9. Ares-6 1.0.2
- **1-5700X-chrome-B**
  - **Complete** - Chrome Combined Load (1 Browser, 6 Tabs Ascending Order): 1. Speedometer 3.1, 2. JetStream 3, 4. Kraken 1.1, 5. Octane 2.0, 3. MotionMark 1.3.2, 6. SunSpider 1.0.2
  - **Complete** - Chrome Combined Load (1 Browser, 6 Tabs Full Cycle): Ascending (1-2-4-5-3-6) followed by Descending (6-3-5-4-2-1)

**AMD 5700X - Firefox**
- **1-5700X-Firefox-A**
  - **Complete** - Firefox Single Suite: 1. Speedometer 3.1, 2. JetStream 3, 3. MotionMark 1.3.2, 4. Kraken 1.1, 5. Octane 2.0, 6. SunSpider 1.0.2 (No combined load test)

**Intel 1230v2 - Chrome**
- **1-1230v2-Chrome-A**
  - **Complete** - Chrome Single Suite: 1. Speedometer 3.1

</details>

<details>
<summary><b>[2026-12-14]</b> 2. Browser VSYNC Benchmarks (Jerry's VSYNC Tester) — Act 1 to 3, Side Quest <b>[Complete]</b></summary>
<br>

- **2-5700X-A** Complete - 5700X Chrome Act 1: Single site open phase stability check
- **2-5700X-B** Complete - 5700X Chrome Act 2: Dual browser simultaneous execution phase check
- **2-5700X-C** Complete - 5700X Chrome Act 3: Dual browser + Dual PotPlayer (YouTube 4K + VSYNC Tester + 720p local video switched live to 1440p YouTube stream)
- **2-1230v2-A** Complete - 1230v2 Chrome Side Quest: Phase stability check on 144Hz monitor connection

</details>

*End of initial baseline log. Subsequent updates follow below.*

<details>
<summary><b>[2026-12-16]</b> 2-5700X-D: 5700X Chrome Act 4 — 1-hour endurance test (Dual Browser + AIMP2) <b>[Complete]</b></summary>
<br>

- **Test Details:** YouTube 4K + VSYNC Tester + AIMP2
<img width="1280" height="718" alt="image" src="https://github.com/user-attachments/assets/0e64888c-2ba0-4280-9e68-8e87529f7523" />

</details>

  <details>
<summary><b>[2026-12-23]</b> 2-5700X-E: 5700X Chrome Act 5 — 1080p 144fps Local Video (Audio On) + VSYNC Tester <b>[Complete]</b></summary>
<br>

- **Details:** Dual-window phase stability verification, recorded via OBS at 144fps (The original recording is archived in GitHub Releases alongside the YouTube upload). *(Updated description for clarity)*
- **Release Archive:** https://github.com/dayblossom/Win11-Optimize-MuraiVaccine/releases/tag/5700x-act5
  <img width="1376" height="780" alt="77777777777777" src="https://github.com/user-attachments/assets/bd45efda-24a2-40a4-af19-6ae5275abae4" />
  https://github.com/dayblossom/Win11-Optimize-MuraiVaccine/releases/tag/5700x-act5

</details>

<details open>
<summary><b>[2026-12-30]</b> 2-5700X-F: 5700X TestUFO Multi-Browser Sync Check (Screenshot Only / QHD 2560x1440) — (144Hz, 2ms Scale) <b>[Complete]</b></summary>

- **Details:** Simultaneous Firefox 162.0.2 (`143.9999 Hz`) & Chrome 159.0.8154.59 Incognito (`144.0000 Hz`) flat 2ms scale VSYNC synchronization captured in a single lossless frame alongside HWiNFO64, MSI Afterburner, Task Manager, and real-time clock. Visuals powered by TestUFO (Mark Rejhon / Blur Busters) in compliance with screenshot guidelines.
- **Release Archive (Lossless PNG):**
  <img width="2560" height="1440" alt="stand" src="https://github.com/user-attachments/assets/e08a890f-b317-4a38-8385-ae623b58f9b1" />

> [!IMPORTANT]
> The preview image above is compressed by GitHub's web uploader. For accurate **1:1 pixel inspection and zooming**, please download the original lossless PNG file (**`stand.png`**, `387 KB / 397,261 bytes`) from the **[[Release Archive](https://github.com/dayblossom/Win11-Optimize-MuraiVaccine/releases/tag/5700x-testufo-2ms)]**.

</details>

<details open>
<summary><b>[2026-12-31]</b> 2-5700X-G: [Act 6] Act Assemble: 4K YouTube + 144fps Local Play + WebGL + VsyncMeter = Sync Horizon (60fps Teaser) <b>[Complete]</b></summary>

- **Verification Report:** [View Detailed Telemetry & Notes](./AMD%205700X/Web%20Browser%20Vsync%20test/Chrome/Act%206/%5BAct%206%5D%20Act%20Assemble%3A%204K%20YouTube%20%2B%20144fps%20Local%20Play%20%2B%20WebGL%20%2B%20VsyncMeter%20%3D%20Sync%20Horizon.md)
- **Key Metrics (Chrome 159.0.8154.59, 4 Separate Instances):**
  - **VSYNC Lock:** `144.000025 Hz` (`vsyncmark 629`)
  - **Input & Network Latency:** Local Click `3.50 ms` | Net Ping RTT `11.4 ms` | Total Feel `15.3 ms`
  - **Multi-Workload:** 4K AV1 YouTube (`3,168 frames`, `5 drops`) + 1080p 144fps Local Loop + RunCell WebGL Fluid + NohBoard OSD
- **Screenshot:**
  <img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/a6d04079-6256-4fc4-b910-991a10157f21" />
https://www.youtube.com/watch?v=GkOkawCSfG4
Note (Jan 2, 2027, 07:39 AM EST): I had already uploaded the video to YouTube, and I just realized I forgot to add the link here on GitHub until now. My mistake!
</details>

## Upcoming Updates
